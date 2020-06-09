To manage all incoming and outgoing data, the `server` uses a hierarchy of entities.

The entity relationships can be represented the following way:
* `User A`
    * `Device #1`
        * `Dataset Definition #1`
            * `Dataset Entry #1`
            * `Dataset Entry #2`
            * `Dataset Entry #3`
        * `Dataset Definition #2`
            * `Dataset Entry #4`
    * `Device #2`
        * `Dataset Definition #3`
            * `Dataset Entry #5`
            * `Dataset Entry #6`

*`User A` has two devices, three dataset definitions and six dataset entries*

## Users and Devices

[`Users`](../blob/master/shared/src/main/scala/stasis/shared/model/users/User.scala) sit at the top of the entity hierarchy and
can have one or more devices; they are the owners of all data.

[`Devices`](../blob/master/shared/src/main/scala/stasis/shared/model/devices/Device.scala) are the source of all data and each
one can have multiple datasets.

## Datasets

A dataset is a collection of collections of data; in other words, a collection of backups.

> *Datasets are not represented by any database entity; the list of entries for a definition are the dataset.*

#### Dataset Definitions

A [`DatasetDefinition`](../blob/master/shared/src/main/scala/stasis/shared/model/datasets/DatasetDefinition.scala) describes a
collection of backups; it defines how many copies of the data should be kept, how many versions and for how long.
At least one `DatasetDefinition` must exist for a `Device` before any backups can be done.

#### Dataset Entries

A [`DatasetEntry`](../blob/master/shared/src/main/scala/stasis/shared/model/datasets/DatasetEntry.scala) is essentially a description
of a backup; an entry in the dataset. Every time a backup runs for a `DatasetDefinition` a new `DatasetEntry` is created
which contains the IDs of all pieces of data and metadata. When performing data recovery, an appropriate `DatasetEntry`
is selected, and the (meta)data it describes is retrieved and restored on the `Device`.

#### Dataset Metadata

Data (for example, a file's content) is kept separately from metadata (file name, permissions, access timestamp); metadata
for each piece of data is collected and stored in an appropriate `DatasetMetadata` entry. These entries and the information
they contain are client-specific; in other words, an Android client would collect and store different metadata from a
desktop client. Regardless of its actual content and shape, the metadata is encrypted on the client and stored on the
`server` as any other piece of data.

> The `DatasetMetadata` for the Linux/macOS client can be found [`here`](../blob/master/client/src/main/scala/stasis/client/model/DatasetMetadata.scala).

## How a Backup Works?

A backup generally has the following steps:
1) The current state of the data/files is collected, along with metadata, and is checked for changes
2) Each piece of data is prepared (compression and encryption) and put in temporary storage on the device (staging)
3) Each staged piece of data is sent to the `server`
4) Collected metadata is serialized, encrypted and sent to the `server`
5) A `DatasetEntry` is created - *the backup is complete*
