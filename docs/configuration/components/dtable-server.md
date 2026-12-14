---
description: Complete reference for dtable-server configuration including row limits, base size limits, persistence, and automation rate settings.
---

# Configuration of dtable-server

This is a cheat sheet for the possible configuration options of [dtable-server](../../introduction/architecture.md#container-dtable-server).
It contains all possible settings that can be configured as well as their default values.

The default values provided here are best-effort (not built automatically). They will be used if no value is defined at all.

??? tip "Configuration changes require a restart"

    New configuration options will only apply after a restart of SeaTable.

## Environment Variables

<!-- md:version 6.2 -->

This section lists the environment variables read by [dtable-server](../../introduction/architecture.md#container-dtable-server).
Please read our guide that explains how you can [customize the configuration](../customizations.md) of your SeaTable instance before you proceed.

### Automations

| Environment Variable                    | Description                                                                | Default |
| --------------------------------------- | -------------------------------------------------------------------------- | ------- |
| `AUTOMATION_RATE_LIMIT_PER_BASE_MINUTE` | Limits the number of automations that can be triggered per base per minute | 1000    |

### Caching

<!-- md:version 7.1 -->

The Golang implementation of `dtable-server` supports configuration of the base cache size.
Eviction happens based on an LRU (least recently used) policy.

| Environment Variable             | Description                   | Default |
| -------------------------------- | ----------------------------- | ------- |
| `DTABLE_SERVER_TOTAL_CACHE_SIZE` | Size of the base cache in MB. | 2000    |

### Persistence

| Environment Variable | Description                                                             | Default |
| -------------------- | ----------------------------------------------------------------------- | ------- |
| `SAVE_INTERVAL`      | Auto-save interval for modified bases, in milliseconds. (300000 = 5min) | 300000  |

### Service URLs

| Environment Variable              | Description                       | Default                |
| --------------------------------- | --------------------------------- | ---------------------- |
| `INNER_DTABLE_WEB_SERVICE_URL`    | dtable-web service URL            | http://127.0.0.1:8000/ |
| `INNER_DTABLE_DB_URL`             | dtable-db service URL             | http://127.0.0.1:7777/ |
| `INNER_DTABLE_STORAGE_SERVER_URL` | dtable-storage-server service URL | http://127.0.0.1:6666/ |

### Row Limits

| Environment Variable  | Description                                                                        | Default |
| --------------------- | ---------------------------------------------------------------------------------- | ------- |
| `BASE_WRITABLE_LIMIT` | Soft limit for rows in a base. Exceeding this shows an error in the web interface. | 100000  |
| `BASE_MAX_ROWS_LIMIT` | Hard limit for rows in a base. Server prevents any writes beyond this number.      | 150000  |

### Base Size Limit

| Environment Variable | Description                                                              | Default |
| -------------------- | ------------------------------------------------------------------------ | ------- |
| `BASE_MAX_SIZE`      | Maximum size of a base's JSON file (excluding assets and big data) in MB | 200     |

## Configuration File (Legacy)

!!! warning "Configuration file is not read anymore from v6.2 onwards"

    `dtable_server_config.json` will not be read anymore after upgrading from v6.1 to v6.2.

    Please migrate any custom settings to the respective [environment variables](#environment-variables).

The following section describes the structure and possible configuration values of the configuration file `dtable_server_config.json`.

??? abstract "Notes about the configuration file format"

    The configuration file uses the **JSON format** (JavaScript Object Notation), which is a lightweight, text-based format for storing and transmitting structured data. It consists of key-value pairs and nested objects, represented by curly braces {}. Comments are not supported in JSON.

    When dealing with special characters like single quotes ', double quotes ", or backslashes , JSON has specific escaping rules. Double quotes " are used to enclose strings, and special characters within strings should be escaped with a backslash.

    JSON is strict about syntax, particularly with commas. Each key-value pair in an object must be separated by a comma, and there should be no trailing comma after the last key-value pair.

**Example configuration**

By default, `dtable_server_config.json` will be empty after the first startup of SeaTable:

```json
{}
```

### Redis

| Parameter                     | Description                              | Default |
| ----------------------------- | ---------------------------------------- | ------- |
| `enable_notification_publish` | Enable real-time notifications via Redis | false   |

### Persistence

`dtable-server` keeps bases in memory. After a certain time, the bases are persisted to storage (via dtable-storage-server).

| Parameter       | Description                                                             | Default |
| --------------- | ----------------------------------------------------------------------- | ------- |
| `save_interval` | Auto-save interval for modified bases, in milliseconds. (300000 = 5min) | 300000  |

### Service URLs

| Parameter                   | Description               | Default                |
| --------------------------- | ------------------------- | ---------------------- |
| `dtable_web_service_url`    | dtable-web service URL    | http://127.0.0.1:8000/ |
| `dtable_db_service_url`     | dtable-db service URL     | http://127.0.0.1:7777/ |
| `dtable_storage_server_url` | dtable-storage-server URL | http://127.0.0.1:6666/ |

??? warning "API-Gateway is not configurable"

    API-Gateway URL is not configurable. It is always `dtable_web_service_url + api-gateway`.

### Row Limits

Please note that increasing this value requires corresponding updates in `dtable_web_settings.py`, as detailed [here](../base-rows-limit.md).

| Parameter             | Description                                                                        | Default |
| --------------------- | ---------------------------------------------------------------------------------- | ------- |
| `base_writable_limit` | Soft limit for rows in a base. Exceeding this shows an error in the web interface. | 100000  |
| `base_max_rows_limit` | Hard limit for rows in a base. Server prevents any writes beyond this number.      | 150000  |

### Base Size Limit

| Parameter       | Description                                                               | Default |
| --------------- | ------------------------------------------------------------------------- | ------- |
| `base_max_size` | Maximum size of a base's JSON file (excluding assets and big data) in MB. | 200     |

### Expert Configuration

It is not recommended to change these values

| Parameter                   | Description                                                                            | Default |
| --------------------------- | -------------------------------------------------------------------------------------- | ------- |
| `worker_threads_num`        | Number of worker threads serving list rows API (for custom shares or view shares only) | 2       |
| `worker_threads_rows_limit` | Maximum rows, returned in custom shares or view shares                                 | 50000   |
| `rows_api_max_limit`        | Maximum number of rows returned by calling list rows API in dtable-server              | 1000    |
| `redirect_list_rows_api`    | Redirect API requests to the API-Gateway.                                              | false   |

### Cluster Setup

For more information on setting up a SeaTable cluster, which is typically suitable for systems supporting hundreds of users, please contact us.

## Deprecated settings

### Automation Limits

The setting `per_minute_trigger_limit`, which allowed limiting the number of automations that could be triggered per base per minute, has been removed in v6.1.
You can use the environment variable `AUTOMATION_RATE_LIMIT_PER_BASE_MINUTE` instead if you want to modify the default setting.

### MariaDB Database Connection

`dtable-server` used to read the database connection settings from `dtable_server_config.json`.
Since version 5.3, `dtable-server` reads these settings from [environment variables](/configuration/overview) instead.

| Parameter  | Description            | Default           |
| ---------- | ---------------------- | ----------------- |
| `host`     | MariaDB server address | `$DB_HOST`        |
| `user`     | MariaDB username       | root              |
| `password` | MariaDB password       | `$DB_ROOT_PASSWD` |
| `database` | Database name          | dtable_db         |
| `port`     | MariaDB server port    | 3306              |

### Redis Connection

`dtable-server` used to read the Redis connection settings from `dtable_server_config.json`.
Since version 5.3, `dtable-server` reads these settings from [environment variables](/configuration/overview) instead.

| Parameter                     | Description                              | Default |
| ----------------------------- | ---------------------------------------- | ------- |
| `redis_host`                  | Redis server address                     | redis   |
| `redis_password`              | Redis password (often empty)             |         |
| `redis_port`                  | Redis server port                        | 6379    |
| `enable_notification_publish` | Enable real-time notifications via Redis | false   |

### Private Key

Starting with version 5.3, it is no longer required to provide `private_key` that is used to sign JWTs inside the configuration file.
`dtable-server` reads this value from the `JWT_PRIVATE_KEY` [environment variable](/configuration/overview) instead.

| Parameter     | Description                                                                                          | Default |
| ------------- | ---------------------------------------------------------------------------------------------------- | ------- |
| `private_key` | Shared secret for dtable_web connection. Must match `DTABLE_PRIVATE_KEY` in `dtable_web_settings.py` |         |

### API-Limits

The API limits mentioned are no longer applicable. Prior to SeaTable version 5.2, separate API limits existed for dtable-server and dtable-db. However, starting with version 5.2, API requests are now handled by the api-gateway, which enforces unified API limits across the platform.

| Parameter             | Description                            | Default |
| --------------------- | -------------------------------------- | ------- |
| `api_req_max`         | Max API calls to a base per minute.    | 600     |
| `api_base_day_max`    | Max API calls to a base per day.       | 5000    |
| `rows_api_minute_max` | Max listing rows API calls per minute. | 100     |
| `rows_api_hour_max`   | Max listing rows API calls per hour.   | 6000    |

### Slave-Mode and Database-Split

These functions are deprecated and not maintained further.
