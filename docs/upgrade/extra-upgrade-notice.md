---
description: Version-specific upgrade notices and required configuration changes for each SeaTable Server release.
---

# Extra upgrade notice

## 7.1

??? info "dtable-storage-server listens on 127.0.0.1 by default"

    Starting with v7.1, the default value of `STORAGE_SERVER_HOST` has been changed from `0.0.0.0` to `127.0.0.1`.
    As a consequence, `dtable-storage-server` is only reachable from within its own container.

    This does not affect the default setup, since all components connect to `dtable-storage-server` via `127.0.0.1`.
    If you have a custom setup in which `dtable-storage-server` must be reachable from other containers or nodes, set `STORAGE_SERVER_HOST=0.0.0.0` explicitly.

    See the [configuration of dtable-storage-server](../configuration/components/dtable-storage-server.md#general) for more information.

## 7.0

The upgrade to v7.0 should be straightforward: Update the `.yml` files as usual, add the two new `.yml` files to the `COMPOSE_FILE` variable and apply the changes as described in the [upgrade manual](./upgrade-manual.md).

What exactly you have to do:

Version v7.0 splits two components out of the `seatable-server` container into **dedicated containers**.
Both of them are required, so you have to add `dtable-server.yml` and `seatable-automation-worker.yml` to the `COMPOSE_FILE` variable inside your `/opt/seatable-compose/.env` file before starting the upgraded instance:

```bash
sed -i "s/COMPOSE_FILE='\(.*\)'/COMPOSE_FILE='\1,dtable-server.yml'/" /opt/seatable-compose/.env
sed -i "s/COMPOSE_FILE='\(.*\)'/COMPOSE_FILE='\1,seatable-automation-worker.yml'/" /opt/seatable-compose/.env
```

??? warning "dtable-server now runs in its own container"

    Up to v6.2, `dtable-server` was one of the services inside the `seatable-server` container.
    Starting with v7.0, it runs in a dedicated container and must be activated by adding `dtable-server.yml` to the `COMPOSE_FILE` variable.
    Without it, SeaTable still starts, but bases can no longer be opened.

    Customizations of `dtable-server` (e.g. environment variables such as `BASE_MAX_ROWS_LIMIT`) now belong to the `dtable-server` service instead of the `seatable-server` service.
    If you use a `custom-seatable-server.yml` file, move these settings to a `custom-dtable-server.yml` file and add it to the `COMPOSE_FILE` variable after `dtable-server.yml`.

    See [customizations](../configuration/customizations.md) and the [configuration of dtable-server](../configuration/components/dtable-server.md) for more information.

??? warning "Automation rules require the new seatable-automation-worker container"

    Automation rules are no longer executed inside the `seatable-server` container.
    The new `seatable-automation-worker` container is a dedicated component that reads pending automation tasks from Redis, runs the configured actions and publishes the results back to Redis.

    Add `seatable-automation-worker.yml` to the `COMPOSE_FILE` variable to activate it.
    Without it, automation rules are not executed.

    See the [architecture overview](../introduction/architecture.md#container-seatable-automation-worker) and the [configuration of seatable-automation-worker](../configuration/components/seatable-automation-worker.md) for more information.

??? warning "SAML login requires an additional setting"

    This only affects you if you have configured [SAML](../configuration/authentication/saml.md) in `dtable_web_settings.py`.
    SAML configured by a team admin in the team settings ([SAML for Teams](../configuration/authentication/saml-team.md)) is not affected.

    When a user logs in via SAML, SeaTable downloads the metadata of your identity provider (IdP) from `SAML_REMOTE_METADATA_URL`.
    Starting with v7.0, SeaTable checks the signature of this metadata to make sure it really comes from your IdP.
    For this check you have to tell SeaTable which certificate to use.
    **Without an additional setting, the SAML login stops working after the upgrade.**

    Add **one** of the following settings to `dtable_web_settings.py` and restart SeaTable:

    - **Recommended:** `SAML_METADATA_CERT = '/shared/certs/idp.crt'`. SeaTable checks the metadata with this certificate. Use the certificate your IdP signs its metadata with. In most cases, this is the certificate that you already saved as `idp.crt`. This option only works if your IdP actually signs its metadata.
    - **Alternative:** `SAML_METADATA_ALLOW_UNSIGNED = True`. SeaTable uses the metadata without checking it, just like in previous versions. This is less secure. Use it only if your IdP does not sign its metadata.

    See [SAML › Verifying the IdP metadata](../configuration/authentication/saml.md#verifying-the-idp-metadata) for how to find out whether your IdP signs its metadata.

??? info "Ping endpoints of `dtable-db` and `dtable-server` are no longer exposed"

    The `/dtable-server/ping/` and `/dtable-db/ping/` endpoints are not proxied by NGINX anymore and now return a 404 error.
    If you monitor these URLs from outside, remove them from your monitoring configuration.

??? info "`seatable-ai-standalone.yml` is no longer included"

    The release artifact no longer contains the file `seatable-ai-standalone.yml`.
    If you reference it in the `COMPOSE_FILE` variable in your `.env` file, replace it with `seatable-ai.yml` or maintain your own compose file.

??? info "New versions of additional components"

    We have updated some additional components to new versions. This only affects you if you use them.
    The table lists what you should know about each one.

    | Component | Upgrade | What to know |
    | --- | --- | --- |
    | Uptime Kuma | 1.23 → 2.5 | The database is migrated on the first start. This can take from minutes to hours. Back up `/opt/uptime-kuma` and do not stop the container during the migration (`docker logs -f uptime-kuma` shows the progress). See the [migration guide](https://github.com/louislam/uptime-kuma/wiki/Migration-From-v1-To-v2). |
    | Zabbix | 6.4 → 7.0 LTS | The database `zabbix` is upgraded automatically on the first start of `zabbix-server` (`docker logs -f zabbix-server` shows the progress). Back up the database before the upgrade. Zabbix 6.4 does not start with MariaDB 11.8. |
    | Dozzle | 8 → 11 | Your existing `users.yml` keeps working. |
    | Collabora Online | 25.04 → 26.04 | The image no longer contains a shell, so `docker exec -it collabora bash` does not work anymore. |
    | OnlyOffice | 9.4 → 10.0 | `onlyoffice.yml` now uses the tag `10.0`, so you get new 10.0 patch releases with `docker compose pull`. |

??? info "Changed startup parameters and HTTP headers"

    The default configuration of some components has changed:

    - **MariaDB**: Started with `--max-allowed-packet=32M`, which mitigates issues with very large operations (e.g. importing large tables from XLSX files).
    - **Caddy**: Compression with `gzip` and `zstd` is now enabled. The `X-XSS-Protection` header is changed from `1; mode=block` to `0`.
    - **NGINX**: Additionally sets `X-Forwarded-Proto $http_x_forwarded_proto`.

    These changes are applied automatically. No action is required on your side.

## 6.2

Version v6.2 requires various configuration updates.

!!! info "Need Help Upgrading? "

    If you’re unsure how to apply the required changes or would like us to review your configuration, feel free to reply to [this thread in our community forum](https://forum.seatable.com/t/seatable-v6-2-upgrade-need-help-upgrading/7436).
    We’ll be happy to help you update your deployment and ensure the upgrade goes smoothly.

In order to make the upgrade process easier, we have added a script to the release artifact that you'll be downloading as part of the upgrade process.
You can run the script by executing the following command:

```bash
cd /opt/seatable-compose
./migrate/migrate_6.1_6.2.sh
```

!!! info "Script can be executed multiple times"

    The script can be executed multiple times.
    You can use this mechanism to check whether you've already migrated all required configuration settings and removed the deprecated configuration files.
    In addition, the script creates a backup of the whole `conf/` directory inside `/opt/seatable-server/seatable/` at the beginning of every execution.

The script handles the following steps **automatically**:

- Moving the `SECRET_KEY` variable from `dtable_web_settings.py` to the `.env` file
- Cleaning up unused configuration settings from `dtable_web_settings.py`

In addition, the script checks your current configuration files and lists required **manual changes**:

- The configuration files `dtable-api-gateway.conf`, `dtable-db.conf`, `dtable-events.conf`, `dtable-storage-server.conf` and `dtable_server_config.json` have been **deprecated** and **must be removed**
    - Any non-default settings must be **migrated to environment variables**
    - If you haven't modified the configuration files, there's no need to set additional environment variables
- If you've enabled S3 storage for base snapshots and assets, you'll need to migrate these configuration settings to environment variables
- If you've enabled SeaTable AI, the LLM provider configuration must be migrated into the new `seatable_config.yaml` configuration file
    - This is necessary in order to allow the configuration of _multiple_ LLM providers for different tasks

---

### List of Changes

??? danger "Breaking changes inside SeaTable's Python client"

    This breaking change affects systems that make use of the [Python pipeline](../installation/components/python-pipeline.md) in order to run Python scripts (either manually or within automations).
    The [Python client](https://developer.seatable.com/python/) included in the `seatable/seatable-python-runner` image has been upgraded to version 4.0.0.
    This release includes breaking changes to the format of the `context` object and the response format of the `query()` method.

    Please refer to the [forum post](https://forum.seatable.com/t/important-changes-related-to-python-client-in-seatable-6-2/7435) for more information.

??? warning "Multiple configuration files have been deprecated"

    The configuration files `dtable-api-gateway.conf`, `dtable-db.conf`, `dtable-events.conf`, `dtable-storage-server.conf` and `dtable_server_config.json` have been **deprecated** and **must be removed** prior to upgrading to SeaTable v6.2.
    Any non-default settings must be **migrated to environment variables**
    If you haven't modified the configuration files, there's no need to set additional environment variables.

    You can find more information on the page for each individual component:

    - [api-gateway](../configuration/components/dtable-api-gateway.md)
    - [dtable-db](../configuration/components/dtable-db.md)
    - [dtable-events](../configuration/components/dtable-events.md)
    - [dtable-server](../configuration/components/dtable-server.md)
    - [dtable-storage-server](../configuration/components/dtable-storage-server.md)

??? warning "Configuration of email settings inside the configuration file is deprecated"

    The configuration of email settings inside the `dtable_web_settings.py` config file has been deprecated.
    Please switch to **environment variable**-based configuration instead.
    You can find more detailed information in this [article](../configuration/sending-email.md).

??? warning "S3 configuration must be migrated to environment variables"

    The configuration of S3 bucket names and credentials inside the configuration files has been deprecated.
    Please switch to **environment variable**-based configuration instead.
    You can find more detailed information in this [article](../installation/advanced/s3.md).

??? warning "S3 configuration requires an additional bucket"

    If you're using S3 to store bases, files and pictures, you'll now have to configure an additional bucket for user avatars.
    This can be achieved by setting the `S3_AVATAR_BUCKET` environment variable inside your `.env` file.
    Please note that this bucket must be publicly accessible via HTTP(S) since the user avatars are loaded directly from this bucket.
    You can find more detailed information in this [article](../installation/advanced/s3.md).

??? warning "LLM provider configuration must be migrated to `seatable_config.yaml`"

    If you've deployed [SeaTable AI](../installation/components/seatable-ai.md) alongside SeaTable, you'll now have to migrate the LLM provider configuration
    to the new `seatable_config.yaml` config file. This is required since SeaTable AI now supports multiple LLM providers.
    You can find more detailed information in this [article](../installation/components/seatable-ai.md#llm-provider-configuration).

??? warning "Configuration of base with custom templates must be migrated to environment variables"

    The configuration of a custom base that can be used to define [base templates](../customization/templates.md) inside `dtable_web_settings.py` has been deprecated.
    Please switch to **environment variable**-based configuration instead.
    You can find more detailed information in this [article](../customization/templates.md).

??? warning "Included n8n deployment: PostgreSQL 11 -> 16"

    The following section is only relevant if you have deployed n8n alongside SeaTable using the included `n8n.yml` file.
    We've upgraded the PostgreSQL version of the documented n8n deployment from version 11 to version 16.
    This requires dumping and restoring your PostgreSQL database **before** running the upgrade.
    Please follow the steps outlined in the [PostgreSQL docs](https://www.postgresql.org/docs/current/upgrading.html).

??? info "Change to the quota configuration for Python scripts"

    The `scripts_running_limit` quota has been renamed to `scripts_running_limit_per_user`.
    Please note that your installation is only affected if you've explicitly configured user roles and set the `scripts_running_limit` quota.

    As a result, this quota now applies _per user_, while the total quota within a team will be shared across all team users.

    Please refer to [Roles and Permissions](../configuration/roles-and-permissions.md) for more information on all quotas.

## 6.1

Several Docker image tags have been updated to newer versions. These changes are applied automatically when you pull the latest images. Remember to also update your [plugins](../configuration/plugins.md).

??? warning "Python Pipeline requires explicit activation"

    Starting with version 6.1, the default value for `ENABLE_PYTHON_SCRIPT` has been changed from `true` to `false`. If you use the Python Pipeline, you must ensure that `ENABLE_PYTHON_SCRIPT=true` is set in your `/opt/seatable-compose/.env` file. Without this setting, Python script execution will be disabled after the upgrade.

## 6.0

**No special steps are required for this upgrade.**

Most services received updated Docker image tags. For example, MariaDB was upgraded from version 11.4 to 11.8. These updates run smoothly and do not require any changes on your side.

??? info "AI-Powered Automations Require Additional Container"

    Starting with SeaTable 6.0, AI-powered automations are available as an optional new feature. To enable this functionality, you must add the `seatable-ai` container to your existing SeaTable installation. The container handles all AI-related processing tasks. For installation and configuration details, see [seatable-ai](../installation/components/seatable-ai.md). 

??? info "Assignment of IPv6 addresses to containers"

    We updated the Caddy configuration to enable containers to receive proper IPv6 addresses, enhancing logging accuracy and network compatibility. If your server has IPv6 disabled, Docker containers may fail to start. In that case, set `ENABLE_IPV6=false` in your `.env` file to disable IPv6 support. 
    
    [Read more about IPv6 and Docker](../installation/advanced/ipv6-support.md)


## 5.3

SeaTable v5.3 introduces several significant changes. To make the transition as smooth as possible, we’ve provided a script that handles most of the work for you. Simply run the script to get started.

```bash
bash /opt/seatable-compose/migrate/migrate_5.2_5.3.sh
```

Of course, you can skip this script and make the changes manually. The following sections explain each change in detail, but this approach requires a deeper understanding of SeaTable and Docker.

??? warning "Centralized secret for secure communication"

    SeaTable uses a **JWT secret** for secure communication between the SeaTable components: `dtable-web`, `dtable-server` and `dtable-db`. 
    
    Before v5.3, this secret was stored in `dtable_web_settings.py` and `dtable_server_config.json`. 
    
    Starting with v5.3, this **JWT secret** should be provided via environment variable `JWT_PRIVATE_KEY` in your `/opt/seatable-compose/.env` file. 

    === "Script (easy way)"

        Execute the migration script below; you only need to run it once.
 
        ```bash
        bash /opt/seatable-compose/migrate/migrate_5.2_5.3.sh
        ```

    === "Manual"

        - Retrieve the value of `private_key` from `dtable_server_config.json`.
        - Add the environment variable `JWT_PRIVATE_KEY=xxx` to your .env file.
        - Remove the `private_key` entry from `dtable_server_config.json`.
        - Remove the `DTABLE_PRIVATE_KEY` entry from `dtable_web_settings.py`.

??? warning "Centralized MariaDB and Redis configuration"

     Starting with version 5.3, SeaTable no longer stores database and Redis credentials in configuration files, but centrally as environment variables. This eliminates redundant configuration settings and makes the configuration files much smaller.

    === "Script (easy way)"

        Execute the migration script below; **you only need to run it once**.

        ```bash
        bash /opt/seatable-compose/migrate/migrate_5.2_5.3.sh
        ```

    === "Manual"

        - Open `/opt/seatable-compose/.env` and rename the variable `SEATABLE_MYSQL_ROOT_PASSWORD` to `MARIADB_PASSWORD`.
        - Open `/opt/seatable-server/seatable/conf/dtable-events.conf` and remove the entire `[DATABASE]` and `[REDIS]` sections.
        - Open `/opt/seatable-server/seatable/conf/dtable_server_config.json` and remove the three lines with `redis_` and the five lines related to `mariadb` (host, user, password, database, port).
        - Open `/opt/seatable-server/seatable/conf/dtable_web_settings.py` and remove the entire blocks for `DATABASES = {...}` and `CACHES = {...}`.
        - Open `/opt/seatable-server/seatable/conf/seafile.conf` and remove the entire `[database]` section.

        In most cases the `dtable_server_config.json` should now only contain `{}`.

??? warning "Mandatory API Gateway in Nginx"

    Starting with version 5.3, the SeaTable API Gateway is used to handle all base loading and websocket connections. This requires significant changes to the nginx configuration file.
    Due to the complexity and potential for errors, we have decided to provide the nginx configuration file together with the yml files and to mount the configuration into the container.

    === "Mount configuration file (easy way)"

        You don't have to do anything. The file `/opt/seatable-compose/config/seatable-nginx.conf` will be mounted to the container. 
        The old configuration file located at `/opt/seatable-server/seatable/config/nginx.conf` is no longer used and can be removed.

    === "Manual"

        - Remove or comment out the volume mount of the nginx configuration from `seatable-server.yml`. Please note that changes to the .yml files are overwritten with the next update. Create a `custom-xxx.yml` file instead.
        - Remove the locations `/dtable-db` and `dtable-server`
        - Change the location `/socket.io` to `/api-gateway/socket.io/`, and update `http://dtable_servers` to `http://127.0.0.1:7780/socket.io/`

        It should look like this:

        ```conf
            # OLD:
            #location /socket.io {
            #    proxy_pass http://dtable_servers;

            # NEW:
            location /api-gateway/socket.io/ {
                proxy_pass http://127.0.0.1:7780/socket.io/;
        ```

??? info "Migration of comments"

    Before 5.3, comments in the base and universal app were handled separately. With 5.3, these comments are merged. 
    After starting the SeaTable container, you need to run this command *once* to migrate the comments. Don't re-execute it, otherwise your comments will be merged twice.

    First enter the docker container.

    ```bash
    docker exec -it seatable-server bash
    ```

    Then merge the comments.

    ```bash
    cd /opt/seatable/seatable-server-latest/dtable-web
    seatable.sh python-env manage.py merge_app_comments_to_base
    ```

??? info "Database Cleanup"

    With 5.3, SeaTable automatically enables periodic database cleanup tasks **for new installations** .
    This behavior is deliberately not enabled for existing installations.

    However, we strongly recommend enabling these tasks to ensure that your database stays performant. It also prevents your server from running out of disk space.

    You can achieve this by setting the following option in `/opt/seatable-server/seatable/conf/dtable-events.conf`:

    ```ini
    [CLEAN DB]
    enabled = true
    ```

    Please refer to [this document](../configuration/components/dtable-events.md#clean-db) for detailed information on the possible configuration options.

??? info "ccnet.conf is obsolete"

    The configuration file `ccnet.conf` is no longer necessary and can be removed. 

    === "Script (Easy Way)"

        Execute the migration script below; you only need to run it once.

        ```bash
        bash /opt/seatable-compose/migrate/migrate_5.2_5.3.sh
        ```

    === "Manual"

        Remove the configuration file `/opt/seatable-server/seatable/conf/ccnet.conf`.

??? info "New Report Design plugin"

    We've developed a new report design plugin, which requires an additional Docker container on your SeaTable server. For installation, follow the instructions available [here](../installation/components/seadoc.md). 

??? info "Maps Plugin utilizes two API Keys"

    The Google Maps Plugin now uses two separate Google API keys instead of one. Please refer to the [documentation for further details](../configuration/plugins.md#map-plugin).

## 5.2

??? warning "From Two to One: Redis Unifies Caching, Retiring Memcached"

    Starting with version 5.2, Redis replaces Memcached as the default cache. Memcached has been removed from the `seatable-server.yml` file in [seatable-release](https://github.com/seatable/seatable-release).
    This reduces the number of required caching containers from two to one.

    **The following changes are required, if you're upgrading SeaTable to version 5.2**

    Updating your caching configuration in `/opt/seatable-server/seatable/conf/dtable_web_settings.py`:

    Replace this:

    ```py
    CACHES = {
        'default': {
            'BACKEND': 'django_pylibmc.memcached.PyLibMCCache',
            'LOCATION': 'memcached',
        },
        'locmem': {
            'BACKEND': 'django.core.cache.backends.locmem.LocMemCache',
        },
    }
    COMPRESS_CACHE_BACKEND = 'locmem'
    ```

    With this:

    ```py
    CACHES = {
        'default': {
            'BACKEND': 'django.core.cache.backends.redis.RedisCache',
            'LOCATION': 'redis://redis:6379',
        }
    }
    ```

    - Remove the line with `COMPRESS_CACHE_BACKEND`.
    - Adjust `redis://redis:6379` if your Redis container name or port differ. (`redis://<container-name>:<container-port>`)

    Restart SeaTable:

    ```bash
    docker exec -it seatable-server bash
    seatable.sh restart # Run inside the container
    ```

    If the Memcached container is still running, you can now stop it and remove it.

    ```bash
    docker stop memcached
    ```

??? warning "S3 with Memcached"

     If you're using S3 object storage for files and pictures AND have Memcached configured in your `seafile.conf` file, it is crucial that you update your configuration. Otherwise you can ignore this notice.

    Please follow the instructions in our help article about [caching for S3](../installation/advanced/s3.md#s3-for-files-and-pictures).

??? info "New Snapshot and Backup Retention Strategy"

    With version 5.2, SeaTable introduces a tiered retention strategy for Big Data Backups and Base Snapshots. While updating your settings is optional, it's recommended to take advantage of the new features. You can find the new options in:

    - [dtable-db.conf](../configuration/components/dtable-db.md)
    - [dtable-storage-server.conf](../configuration/components/dtable-storage-server.md)

??? info "New Whiteboard plugin"

    The Excalidraw-based whiteboard plugin introduced in v5.0 was deprecated and removed in v5.3. A new whiteboard plugin using [tldraw](https://tldraw.dev) has been developed, which requires an additional Docker container on your SeaTable server.

    For installation, follow the instructions available [here](../installation/components/whiteboard.md). You can easily copy and paste your drawings from the old plugin to the new one. If you have any problems, please report at the [forum](https://forum.seatable.com).

## 5.1

There are no version-specific changes required.

## 5.0

??? warning "API gateway mandatory for external links and big data"

    Starting with version 5.0, all requests for external links, external view links or big data views are routed through the API gateway. If you haven't configured the API gateway with version 4.4, you need to do so now for version 5.0.

    To configure the API gateway, add the following location block to your `/opt/seatable-server/seatable/conf/nginx.conf` file. Insert this section at the end of the configuration file, just before the final closing curl bracket:

    ```sh
    location /api-gateway/ {
        add_header Access-Control-Allow-Origin *;
        add_header Access-Control-Allow-Methods GET,POST,PUT,DELETE,OPTIONS;
        add_header Access-Control-Allow-Headers "deviceType,token, authorization, content-type";
        if ($request_method = 'OPTIONS') {
            add_header Access-Control-Allow-Origin *;
            add_header Access-Control-Allow-Methods GET,POST,PUT,DELETE,OPTIONS;
            add_header Access-Control-Allow-Headers "deviceType,token, authorization, content-type";
            return 204;
        }
        proxy_pass         http://127.0.0.1:7780/;
        proxy_redirect     off;
        proxy_set_header   Host              $http_host;
        proxy_set_header   X-Real-IP         $remote_addr;
        proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Host  $server_name;
        proxy_set_header   X-Forwarded-Proto $scheme;
        access_log         /opt/nginx-logs/api-gateway.access.log seatableformat;
        error_log          /opt/nginx-logs/api-gateway.error.log;
    }
    ```

    Afterwards check your nginx configuration file for syntax errors and then restart nginx.

    ```bash
    docker exec seatable-server nginx -t
    docker exec seatable-server nginx -s reload
    ```

??? info "Force usage of API gateway endpoints"

    The following configuration is optional and can be omitted if you have no issues with API performance, rate limits, and resources. Yet, we recommend using the new `/api-gateway/` endpoints for faster responses and reduced workload on your SeaTable Server.

    To enforce redirection of the `List Rows` and `Get Row` calls to the API gateway, append the following codeblock to your `dtable_server_config.json` file:

    ```json
    "redirect_list_rows_api": true,
    "dtable_web_service_url": "https://seatable.example.com/"
    ```

    Replace `seatable.example.com` with your SeaTable Server hostname (include the trailing '/').

    Afterwards, restart SeaTable with:

    ```bash
    docker exec -it seatable-server /shared/seatable/scripts/seatable.sh restart
    ```

## 4.4

??? warning "Migration to storage server required"

    **Important:** This change applies only to users whose initial installed SeaTable Server version was 1.x or 2.x.:

    With SeaTable Server version 3.0, a new storage server was introduced, which is the default storage type of bases since 3.0. If you started with version 1.x or 2.x, you might need to migrate some of your bases, because SeaTable will stop supporting the old storage mechanism with version 4.4.

    The migration is easy. First, ensure that you have the following setting in your `dtable_web_settings.py`:

    ```py
    NEW_DTABLE_IN_STORAGE_SERVER = True
    ```

    Then, run these commands to migrate your bases:

    ```sh
    # list number of bases that are not stored in storage-server
    docker exec -it seatable-server /templates/migrate_bases.sh --list

    # migrate 10 bases to storage-server (repeat this command until all bases are migrated)
    docker exec -it seatable-server /templates/migrate_bases.sh --migrate 10
    ```

    Afterwards, restart SeaTable with:

    ```bash
    docker exec -it seatable-server /shared/seatable/scripts/seatable.sh restart
    ```

??? warning "New API gateway"

    With this version, we have introduced a new component to SeaTable Server: the API gateway. This optimized API handler is designed to efficiently manage external API requests for base operations. The API gateway is now started by default and requires no additional configuration files. However, you will need to update your nginx configuration to make the new API endpoints, located at `/api-gateway/`, accessible.

    To add this new location, please modify your `/opt/seatable-server/seatable/conf/nginx.conf` file. You can add the following section at the end of the configuration file, just before the final closing bracket:

    ```sh
    location /api-gateway/ {
        add_header Access-Control-Allow-Origin *;
        add_header Access-Control-Allow-Methods GET,POST,PUT,DELETE,OPTIONS;
        add_header Access-Control-Allow-Headers "deviceType,token, authorization, content-type";
        if ($request_method = 'OPTIONS') {
            add_header Access-Control-Allow-Origin *;
            add_header Access-Control-Allow-Methods GET,POST,PUT,DELETE,OPTIONS;
            add_header Access-Control-Allow-Headers "deviceType,token, authorization, content-type";
            return 204;
        }
        proxy_pass         http://127.0.0.1:7780/;
        proxy_redirect     off;
        proxy_set_header   Host              $http_host;
        proxy_set_header   X-Real-IP         $remote_addr;
        proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Host  $server_name;
        proxy_set_header   X-Forwarded-Proto $scheme;
        access_log         /opt/nginx-logs/api-gateway.access.log seatableformat;
        error_log          /opt/nginx-logs/api-gateway.error.log;
    }
    ```

    Afterwards check your nginx configuration file for syntax errors and restart nginx.

    ```bash
    docker exec seatable-server nginx -t
    docker exec seatable-server nginx -s reload
    ```

??? info "New Docker container for easy backup"

    We've added a new backup container to our lineup of components to simplify your backup process. Using Docker, installation is quick and easy. Our selected backup software, [restic](https://restic.net), supports a wide range of backup targets, including S3, Backblaze, local storage, and more. With restic's reliability, your data is secure with every backup.

## 4.3

??? warning "New default setup with multiple predefined yml files"

    Version 4.3 introduces a new installation method relying on multiple yml files, an .env file and caddy as new reverse proxy. This setup is more convenient and will be the basis for all future explanations.

    It is not mandatory to switch to this new setup but it is recommended. Read this [article for more information](./migrate-seatable-release.md).

??? info "MariaDB container healthchecks"

    This help is important if your MariaDB container remains unhealthy after executing `docker compose up -d`. This issue arises specifically if your initial MariaDB version was below 10.6 and you have now upgraded to a newer version. Older versions did not create the required health check user in the local database, causing the health checks to fail.

    We have provided a simple script for you to download and create the necessary health check user. Please use the following commands to download and execute it. The script assumes the MariaDB container is running and that you have followed all installation instructions outlined in this manual.

    ```bash
    curl -sSL https://admin.seatable.com/downloads/add_mariadb_healthcheck.sh | bash
    ```

    If you wish to review the script's functionality, simply open it in your browser: [Add MariaDB Healthcheck Script](https://admin.seatable.com/downloads/add_mariadb_healthcheck.sh).

    The script essentially adds the user `healthcheck` to the MariaDB database and stores the credentials in a file accessible to the container."

??? info "Django CSRF protection"

    Django 4.* has introduced a new check for the origin http header in CSRF verification. It now compares the values of the origin field in HTTP header and the host field in HTTP header. If they are different, an error is triggered.

    If you deploy SeaTable behind a proxy, if you use a non-standard port or if you deploy SeaTable in cluster, it is likely that the origin field in HTTP header received by Django and the host field in HTTP header received by Django are different. This mismatch results in a CSRF error.

    You can add `CSRF_TRUSTED_ORIGINS` to `dtable_web_settings.py` to solve the problem:

    ```bash
    CSRF_TRUSTED_ORIGINS = ["https://<your-domain>"]
    ```

## 4.0

??? warning "Big data storage migration needed (Enterprise only)"

    Version 4.0 modifies the data format of the backup of big data storage. Compared with previous upgrades, an additional format migration script needs to be run inside the docker:

    ```bash
    # replace seatable if you container image is called differently.
    docker exec -it seatable /templates/migrate-dtable-db-backups.sh
    ```

??? info "Universal App is now enabled by default"

    The Enterprise Edition enables the Universal app by default. The option ENABLE_UNIVERSAL_APP is removed from `dtable_web_settings.py`.

??? info "Recycle bin is emptied after 30 days"

    SeaTable empties the recycle bin automatically after 30 days. If you want to change this default behaviour, add the following option to your `dtable_web_settings.py`.

    ```python
    TRASH_CLEAN_AFTER_DAYS = 30
    ```

??? info "New API Limits"

    API_THROTTLE_RATES is used to replace the old REST_FRAMEWORK option. Usually the default values of the API_THROTTLE_RATES are good. Change the following values only if need higher limits. Add one of multiple options to your `dtable_web_settings.py`.

    ```python
    API_THROTTLE_RATES = {
    'ping': '3000/minute',
    'anon': '60/minute',
    'user': '3000/minute',
    'sync_common_dataset': '60/minute',
    'password_reset': '10/minute',
    'org-admin': '1000/day',
    'app': '1000/minute',
    'import': '20/minute',   # Limit the rate of API calls for importing via excel/csv
    'export': '20/minute',   # Limit the rate of export base, table and view
    }
    ```

## 3.0

??? warning "New component: dtable-storage-server"

    3.0 adds another component, dtable-storage-server, which provides better performance for persistent storage of bases. A base in SeaTable is saved as a file, which is automatically saved every 5 minutes. In 2.x, this file saved in seaf-server, but seaf-server will keep a version for each save, which will take up a lot of disk space. In 3.0, only one version is actually saved when a snapshot is generated every 24 hours, which saves space. dtable-storage-server is a simple abstract layer of traditional file system and object storage.

    1. For new installation, dtable-storage-server.conf will be generated automatically. For upgrade from 2.x, you need to generate the config file manually

    ```bash
    docker exec -d seatable /shared/seatable/scripts/seatable.sh init
    ```

    dtable-storage-server.conf is as follows

    ```ini
    [general]
    log_dir = /opt/seatable/logs
    temp_file_dir = /tmp/tmp-storage-data

    [storage backend]
    type = filesystem
    path = /opt/seatable/storage-data

    [snapshot]
    interval = 86400
    keep_days = 180
    ```

    2. Add configuration in dtable_web_settings.py so that the newly created bases are saved to the dtable-storage-server, and the old bases are still read and written from seaf-server.

    In dtable_web_settings.py

    ```python
    NEW_DTABLE_IN_STORAGE_SERVER = True
    ```

    3. Enterprise edition needs to add configuration items in dtable-db.conf to automatically back up the archived data in the dtable-db.

    In `dtable-db.conf`

    ```ini
    [backup]
    dtable_storage_server_url = http://127.0.0.1:6666
    backup_interval = 1440
    keep_backup_num = 3
    ```

    4. Migrate bases to storage server

    Run these commands to list and migrate your bases to the new storage server.

    ```sh
    # list number of bases that are not stored in storage-server
    docker exec -it seatable-server /templates/migrate_bases.sh --list

    # migrate 10 bases to storage-server (repeat this command until all bases are migrated)
    docker exec -it seatable-server /templates/migrate_bases.sh --migrate 10
    ```

## 2.7

??? info "Embed into iframes"

    The configuration of the embedded base to other webpages (iframe mode) needs to be modified as follows

    In dtable_web_settings.py

    ```python
    SESSION_COOKIE_SAMESITE = None
                |
                V
    SESSION_COOKIE_SAMESITE = 'None'

    CSRF_COOKIE_SAMESITE = None
                |
                V
    CSRF_COOKIE_SAMESITE = 'None'
    ```

## 2.3

??? warning "Configuration changes of dtable-db"

    In 2.3 version, we made a small change to dtable-db configuration. If you're upgrading from older versions, you have to manually add below option to conf/dtable-db.conf:

    ```ini
    [general]
    ......
    log_dir = /shared/seatable/logs

    ......
    ```

    It's also suggested to change the `total_cache_size` option to a larger value (e.g. 500MB, depending on how much memory you have):

    ```ini
    [dtable cache]
    ......
    total_cache_size = 500

    ......
    ```

    You also need to add access information to dtable-server MySQL database. (You have to change below options based on your conf/dtable-server.json)

    ```ini
    [database]
    host = 127.0.0.1
    user = root
    password = mypass
    db_name = dtable
    ```

    Add `DTABLE_DB_URL` to dtable_web_settings.py

    ```python
    DTABLE_DB_URL = 'https://<your-domain>/dtable-db/'
    ```

    Add dtable-db configuration to nginx.conf

    ```nginx
        location /dtable-db/ {
            proxy_pass         http://127.0.0.1:7777/;
            proxy_redirect     off;
            proxy_set_header   Host              $host;
            proxy_set_header   X-Real-IP         $remote_addr;
            proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
            proxy_set_header   X-Forwarded-Host  $server_name;
            proxy_set_header   X-Forwarded-Proto $scheme;

            access_log      /opt/nginx-logs/dtable-db.access.log seatableformat;
            error_log       /opt/nginx-logs/dtable-db.error.log;
        }
    ```

## 2.1

??? warning "New component: dtable-db"

    2.1 add another component dtable-db, which is used to provide SQL query API (more features will be provided based on this component). For newly installation, the config file will be generated automatically. For upgrade from 2.0, you need to add the config file manually.

    Add a new file conf/dtable-db.conf with the following contents and modify `private_key` according to your instance:

    ```ini
    [general]
    host = 127.0.0.1
    port = 7777

    [storage]
    data_dir = /opt/seatable/db-data

    [dtable cache]
    private_key = "my private key"
    dtable_server_url = "http://127.0.0.1:5000"
    expire_time = 600
    total_cache_size = 1
    clean_cache_interval = 300

    ```

    The value of `private_key` should be the same as the value in `dtable_server_config.json`.

    dtable_server_url should be http://127.0.0.1:5000. You don't need to modify the value.
