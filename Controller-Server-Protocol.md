v0.1: server-sent state
=======================

General
-------

- term: *message*: a single instance of the protocol (i.e. conceptually one "connection" -- exchange of specific information)  
  client request → server response
- for all message types: client initiates communication; server is entirely stateless
- every client request receives an explicit response with content (and if there is no response, the request should be re-sent)
- a nonce is included that identifies a message, it is used to match response to request (and for crypto)
- UDP is used
- everything is little-endian, with the exception of IDs/MAC addresses, as with MAC addresses network byte order is usually used
- if something is wrong with a packet, (the error should be logged and) the packet should be dropped
- request/response format (fits into one UDP packet, max length **TODO**):

  | packet            |          |
  |-------------------|---------:|
  | protocol version  | 2B       |
  | controller ID     | 6B       |
  | nonce             | 18B      |
  | payload           | variable |

  where:
  - protocol version: 0x0001
  - controller ID: unique identifier of the controller (in the format of a MAC address) -- sender or intended recipient
  - nonce: instance identifier -- matches response to request; *must be globally unique per device*; response nonce is `request_nonce ^ 0x1` (i.e. negate the last bit -- @uniqueness)
  - payload: message body (more below); [[encrypted|Controller ↔ Server Protocol#payload-encryption]]

Message body format
-------------------

### Request

| request      |          |
|--------------|---------:|
| request type | 1B       |
| data         | variable |

### Response

| response     |          |
|--------------|---------:|
| request type | 1B       |
| status       | 1B       |
| data         | variable |

where request type is what we are responding to and status is one of `OK`, `ERR`, `TRY_AGAIN`

Request types
-------------

**TODO** more details on error responses

### Note: ISIC IDs representation
As different ISIC card versions have different ID lengths (and IDs can contain arbitrary bytes), ISIC IDs are represented as "Pascal strings" null-padded to 12B: `id[0]` is the length of this ISIC's ID, `id[1]..id[id[0]]` is the ISIC number and the rest is 0's.

#### `PING`
send current device status; get server time, current DB and FW versions, state

##### Request
| PING        |    |
|-------------|---:|
| client_time | 8B |
| db_version  | 4B |
| fw_version  | 4B |
| state       | 1B |

##### Response
| PING              | OK |
|-------------------|---:|
| server_time       | 8B |
| newest_db_version | 4B |
| newest_fw_version | 4B |
| new_state         | 1B |

where a newer db_version or fw_version > older

Note: in future versions, `PING` might contain device type so that server can know what firmware it is interested in

#### `XFER`
ask the server to transfer a file chunk

##### Request
| XFER         |    |
|--------------|---:|
| type         | 1B |
| version_from | 4B |
| version_to   | 4B |
| offset       | 2B |
| length       | 2B |

where
 - `type` is `FW` or `DB`
 - `version_*` is a version identifier; it should be one received in a recent PING
 - for FW: `version_from = 0x0`, `version_to` is the requested firmware (assume it is a Position-Independent Executable -- image of the new firmware that can be run from any address)
 - for DB: DB diff between the specified versions  
   array of (ISIC IDs, states) where something has changed from `version_from` to `version_to`: `[(CardID, StateBits)]`, sorted by `CardID` asc; for `version_from = 0x0` (by definition) returns the whole database

##### Response
| XFER         | OK       |
|--------------|---------:|
| length       | 2B       |
| blob         | variable |

 where length is the actual content length, which may be less than requested or 0 if end of file was reached.

OR

| XFER         | TRY_AGAIN |
|--------------|----------:|
| type         | 1B        |
| version_from | 4B        |
| version_to   | 4B        |
| err_msg      | variable  |

Temporary problem (e.g. connecting to the database failed)

OR

| XFER         | ERR       |
|--------------|----------:|
| type         | 1B        |
| version_from | 4B        |
| version_to   | 4B        |
| err_msg      | variable  |

Bad request, **TODO details**

For the same XFER request, the server must always return the same data, or response with an error if that is not possible (so that failover ⇏ inconsistency).

#### `OPEN`
ask whether we should open the door to this ISIC

##### Request
| OPEN    |     |
|---------|----:|
| isic_id | 12B |

##### Response
| OPEN    | OK  |
|---------|----:|
| isic_id | 12B |

allowed  

OR

| OPEN    | ERR |
|---------|----:|
| isic_id | 12B |

denied  

OR

| OPEN    | TRY_AGAIN |
|---------|----------:|
| isic_id | 12B       |
| err_msg | variable  |

could not connect to the database (or some other transient problem)

#### `LOGS`
send logs

##### Request
| LOGS       |   |
|------------|--:|
| log_record | `sizeof log_record` |
| log_record | `sizeof log_record` |
| ...        |   |

array of `log_record`s, which are described by the following structs:
```c
struct log_doorstate {
    bool opened;
    ISICid isic;
};

struct log_update {
    enum update_type type; // DB or FW
    int32 version_old;
    int32 version_new;
    bool success;
};

...

struct log_record {
    int64_t timestamp;
    char    type; // DOORSTATE or UPDATE or ...
    union {
        log_doorstate doorstate;
        log_update    update;
        ...
    }
}
```

##### Response
| LOGS      | OK |
|-----------|---:|
| timestamp | 8B |

AFTER the log has been written to disk.

#### `CRITICAL`
report a critical error, upon which the server should take immediate action

##### Request
| CRITICAL |    |
|----------|---:|
| code     | 1B |
| message  | variable |

##### Response
| CRITICAL | OK |
|----------|---:|
| code     | 1B |

ACK, action taken.

Payload Encryption
------------------

Payload is encrypted by a device-specific 32-byte key using the [XSalsa20](http://cr.yp.to/snuffle.html#xsalsa) stream cipher and authenticated by [HMAC-SHA-512-256](http://tools.ietf.org/html/rfc2104) (i.e. the first 256 bits of HMAC-SHA-512). We use the configuration/implementation provided by the [NaCl library](http://nacl.cr.yp.to/) (or its variants, specifically [TweetNaCl](http://tweetnacl.cr.yp.to/)) originally described in [this paper](https://github.com/fmfi-svt-gate/server/wiki/coolnacl-20120725.pdf).

Specific implementation notes:
- use `secret_box(m, n, k)`, where `k` is the device-specific key, and `n` is `controller ID | nonce`
- use a RNG for nonce generation, **make sure the RNG is good => negligible collision probability**
- when encrypting, strip the first `crypto_secretbox_ZEROBYTES` bytes of the message; when decrypting, prepend `crypto_secretbox_ZEROBYTES` bytes set to 0x0 to the ciphertext (rationale: why should we transmit zeroes)

*Note: 18B nonces => >2^128 messages per device. Good RNG, birthday paradox blah blah => upper bound: at 10<sup>9</sup> messages per day the collision probability gets above 2<sup>-20</sup> after 10<sup>5</sup> years. Sounds OK to me.*