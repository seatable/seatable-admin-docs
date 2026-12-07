---
description: Configure the maximum number of rows per base in SeaTable, including writable and loading limits for large datasets.
---

# Base supported rows limit

By default, a base contains up to 100,000 rows (excluding archived rows). Above 100,000 rows, the base will become read-only. If more than 150,000 rows, the base will fail to load.

Base rows are limited for the following technical reasons:

* The base is read from the persistent storage (dtable-storage-server) into the memory of dtable-server, and the maximum support size is 600M. This is a limitation of Node.js technology, because a string in Node.js cannot exceed 600M. For safety reason, dtable-server will not attempt to load this base when it exceeds 300M. (Attachments in the base are not counted.)
* When the base is too large, it takes too much time for the server to serialize it and send it to the network when the client loads the base. At this time, the server cannot respond to other requests.

Starting from version 3.4, for private deployment users, if your application scenario needs to support more than 100,000 rows in a base, but the storage space occupied by the base itself is not large (for example, it contains a large number of blank cells), you can modify the server's configuration, to support more than 100,000 rows.

## dtable-server

The configuration depends on your SeaTable version::

=== "SeaTable <= v6.1"
    The following parameters must be added to `dtable_server_config.json`:

      ```json
      {
         "base_writable_limit": 100000,
         "base_max_rows_limit": 150000
      }
      ```

    `base_writable_limit` limits the number of rows that can be written into a base. If a base contains more rows than `base_max_rows_limit`, the server refuses to load it into memory. `base_max_rows_limit` must be greater than `base_writable_limit`.
=== "SeaTable v6.2"
    Two environment variables must be configured on the `seatable-server` container.
    Please read our [guide](./customizations.md) that explains how to configure these additional environment variables before proceeding.

    ```yaml
    services:
      seatable-server:
        environment:
          - BASE_WRITABLE_LIMIT=100000
          - BASE_MAX_ROWS_LIMIT=150000
    ```

    `BASE_WRITABLE_LIMIT` limits the number of rows that can be written into a base. If a base contains more rows than `BASE_MAX_ROWS_LIMIT`, the server refuses to load it into memory. `BASE_MAX_ROWS_LIMIT` must be greater than `BASE_WRITABLE_LIMIT`.
=== "SeaTable v7.0+"
    Starting with v7.0, `dtable-server` runs in its own container.
    The two environment variables must therefore be set on the `dtable-server` service.
    Please read our [guide](./customizations.md) that explains how to configure these additional environment variables before proceeding.

    ```yaml
    services:
      dtable-server:
        environment:
          - BASE_WRITABLE_LIMIT=100000
          - BASE_MAX_ROWS_LIMIT=150000
    ```

    `BASE_WRITABLE_LIMIT` limits the number of rows that can be written into a base. If a base contains more rows than `BASE_MAX_ROWS_LIMIT`, the server refuses to load it into memory. `BASE_MAX_ROWS_LIMIT` must be greater than `BASE_WRITABLE_LIMIT`.

## dtable-web

`dtable_web_settings.py`

```python
BASE_WRITABLE_LIMIT = 100000
```

This is used to let the Web UI to become read-only when rows exceed the limit.
