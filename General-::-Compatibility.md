### [`v1.0.0`](https://github.com/sndnv/stasis/releases/tag/v1.0.0) - Initial Release

> ⚠️ Due to a bug in the client's file encryption key generation, `v1.0.0` of any of the clients should **NOT** be used!

***

### [`v1.1.2`](https://github.com/sndnv/stasis/releases/tag/v1.1.2) - Client-side credentials management

> Versions `v1.1.0` and `v1.1.1` are identical to this one (`v1.1.2`); re-releasing was necessary to fix issues with the release process itself.

#### ⚠️ Breaking changes
##### Client file encryption updated
Because of a major security issue (see [this](https://github.com/sndnv/stasis/commit/5f0d992c41c6fb0442548e0c19e46061edc92435) commit), the per-file encryption key generation was updated. _**This is not backwards compatible so all existing backups will become inaccessible!**_ It is best to truncate the `DATASET_ENTRIES` server table and run new backups for all clients.

##### Server API versioning added
A versioning scheme for the server's API was introduced; this means that clients older than `v1.1.0` will not be able to communicate with newer versions of the server and newer clients will not be able to communicate with older versions of the server. Considering that the `v1.0.0` clients should not be used at all (for security reasons), no compatibility/migration options are available and all servers/clients must be updated.

##### New server database table added
For the "Secrets Escrow" feature, a new table was added - `DEVICE_KEYS`. It contains the stored (encrypted) keys of users/devices that explicitly want to store their keys on the server. No automated migration is available so existing instances must be manually updated to have the new table.

For example (PostgreSQL):
```
  CREATE TABLE public."DEVICE_KEYS" (
      "KEY" character varying NOT NULL,
      "VALUE" bytea NOT NULL
  );
  
  ALTER TABLE ONLY public."DEVICE_KEYS"
      ADD CONSTRAINT "DEVICE_KEYS_pkey" PRIMARY KEY ("KEY");
```

Most server tables have the same format so if you are using a different database, you can dump/describe the structure of one of the other tables (for example, `DEVICES`) and simply replace the table name to create the new table.

Also, if this feature is not needed, the table does not have to be created. There is no impact on other functionality within the server but the clients will receive errors if they try to push or pull their keys.

***

### [`v1.1.3`](https://github.com/sndnv/stasis/releases/tag/v1.1.3) - Minor fixes and improvements

#### ⚠️ Breaking changes
None

***