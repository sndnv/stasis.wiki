The [`server`](../blob/master/server) and the [`core`](../blob/master/core) networking/routing expect only encrypted data to be exchanged,
therefore these components will not attempt to interpret it. For security, client services must ensure all outgoing
user data is encrypted before being transferred.

## [`client`](../blob/master/client)

The Linux/macOS client uses [AES](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard) with
[GCM](https://en.wikipedia.org/wiki/Galois/Counter_Mode)
([`AES/GCM/NoPadding`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/javax/crypto/Cipher.html)) for
encrypting and decrypting three types of data:

##### Files and File Parts

Each file that is found to have changed is first compressed then encrypted with its own encryption key, before being
sent to the [`server`](../blob/master/server). If a file is above a certain size, after it is compressed, it is split into smaller
chunks (see limitations); each one of those chunks has a unique encryption key.

##### File Metadata

File metadata is collected at the start of a backup process; at the end of it, the metadata is serialized and encrypted
with its own encryption key; it is then sent to the `server`.

##### Device Secret

Device secrets are used to derive crypto material for the encryption and decryption of files and metadata. When at rest
(stored on the local device), the device secret is encrypted with a key derived from the user's password. 

### Limitations

Various suggestions exist about what is the maximum number of bytes that can be encrypted. The limit for `client` is
set as 4 GB [here](../blob/master/client/src/main/scala/stasis/client/encryption/Aes.scala), which is considerably less than any of the
suggestions. It also seems like a reasonable maximum chunk size as each one of these chunks is one crate/upload to `server`.

> The actual limit for each chunk is configurable via [`stasis.client.ops.backup.max-part-size`](../blob/master/client/src/main/resources/reference.conf)
> and is by default also 4 GB; regardless of the value of that parameter, the limit set in `AES.scala` cannot be exceeded.

> For more information, see https://crypto.stackexchange.com/q/31793 and https://crypto.stackexchange.com/q/44113
