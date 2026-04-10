### [`v1.7.4`](https://github.com/sndnv/stasis/releases/tag/v1.7.1) - Adds publishing of both amd64 arm64 docker images

_No breaking changes_ or changes to the services and clients.

> ⚠️ Due to issues with the release and publishing process, versions `v1.7.2` and `v1.7.3` are not available.

***

### [`v1.7.1`](https://github.com/sndnv/stasis/releases/tag/v1.7.1) - Minor bug fixes

_No breaking changes_

***

### [`v1.7.0`](https://github.com/sndnv/stasis/releases/tag/v1.7.0) - Optimizing client UX and analytics

The `DATASET_ENTRIES` store has two new columns - `CHANGES` and `SIZE`; there's an automatic migration available so no action is needed. The data stored in the `FAILURES` column of the `ANALYTICS_ENTRIES` store has a new schema but it is backwards compatible; no action is needed.

> ⚠️ Due to a bug in the `DATASET_ENTRIES` migration action, version `1.7.1` should be used instead!

***

### [`v1.6.2`](https://github.com/sndnv/stasis/releases/tag/v1.6.2) - Optimizing client memory usage

_No breaking changes_

***

### [`v1.6.1`](https://github.com/sndnv/stasis/releases/tag/v1.6.1) - Service discovery and client analytics

_No breaking changes_

***

### [`v1.6.0`](https://github.com/sndnv/stasis/releases/tag/v1.6.0) - Server actions and events

_No breaking changes_ but various server config/environment variables were refactored; warnings will be emitted on service start if deprecated configuration is used and will suggest replacements. Services will continue operating as normal and will respect the old env vars.

***

### [`v1.5.0`](https://github.com/sndnv/stasis/releases/tag/v1.5.0) - Service discovery and client analytics

_No breaking changes_

***

### [`v1.4.2`](https://github.com/sndnv/stasis/releases/tag/v1.4.2) - Minor bug fixes and improvements

_No breaking changes_

***

### [`v1.4.1`](https://github.com/sndnv/stasis/releases/tag/v1.4.1) - Migration bug fixes

_No breaking changes_

***

### [`v1.4.0`](https://github.com/sndnv/stasis/releases/tag/v1.4.0) - Device commands and local schedules

_No breaking changes_ but a new `DEVICE_COMMANDS` store was added; by default, this version will _not_ create it on start so use `v1.4.2` instead.

***

### [`v1.3.1`](https://github.com/sndnv/stasis/releases/tag/v1.3.1) - Minor bug fixes

_No breaking changes_

***

### [`v1.3.0`](https://github.com/sndnv/stasis/releases/tag/v1.3.0) - UI updates and maintenance

_No breaking changes_

***

### [`v1.2.0`](https://github.com/sndnv/stasis/releases/tag/v1.2.0) - Persistence layer refactor

#### ⚠️ Breaking changes
##### Apache Geode support removed
This data store was never really used so support for it was removed.

##### `identity` table changes
All database tables were refactored to use proper schemas rather than the previous key-value data stores. Automatic migrations at service startup are available, however, _**a database backup should be performed before running this version of `identity`**_. ⚠️ _This migration is destructive and cannot be rolled back._

##### `server` table changes
All database tables were refactored to use proper schemas rather than the previous key-value data stores. Automatic migrations at service startup are available, however, _**a database backup should be performed before running this version of `server`**_. ⚠️ _This migration is destructive and cannot be rolled back._

Additionally, the `RESERVATIONS` table is no longer used and can be safely dropped. Storage reservations are now kept exclusively in memory and are expected to be dropped on server restarts.

***

### [`v1.1.3`](https://github.com/sndnv/stasis/releases/tag/v1.1.3) - Minor fixes and improvements

_No breaking changes_

***

### [`v1.1.2`](https://github.com/sndnv/stasis/releases/tag/v1.1.2) - Client-side credentials management

> Versions `v1.1.0` and `v1.1.1` are identical to this one (`v1.1.2`); re-releasing was necessary to fix issues with the release process itself.

#### ⚠️ Breaking changes
##### Client file encryption updated
Because of a major security issue (see [this](https://github.com/sndnv/stasis/commit/5f0d992c41c6fb0442548e0c19e46061edc92435) commit), the per-file encryption key generation was updated. _**This is not backwards compatible so all existing backups will become inaccessible!**_ It is best to truncate the `DATASET_ENTRIES` and `MANIFESTS` server tables and run new backups for all clients.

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

### [`v1.0.0`](https://github.com/sndnv/stasis/releases/tag/v1.0.0) - Initial Release

> ⚠️ Due to a bug in the client's file encryption key generation, `v1.0.0` of any of the clients should **NOT** be used!