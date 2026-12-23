---
description: Install Collabora Online (CODE) with SeaTable Enterprise for real-time collaborative editing of office documents.
---

# Collabora Online

<!-- md:version 4.3 -->
<!-- md:flag enterprise -->

Collabora Online offers real-time collaboration with office documents in your browser. As soon as you open a file from SeaTable, Collabora opens in a new browser tab and allows real time collaboration. As soon as the last user exits the document by closing his browser window, the document is saved back to the SeaTable base.

This article is about the how to install the CODE version of collabora online.

!!! warning "You have to decide: Collabora OR OnlyOffice"

    Collabora and OnlyOffice are both office editors. You have to decide which one you would like to use. You can not use both in parallel.

!!! note "Use a separate host, if you expect many users"

    Collabora Online (CODE) can be installed on the same host as SeaTable Enterprise Edition. If Collabora Online is used regularly and by many users, the host should be fitted with sufficient cores and RAM or you should install Collabora on a separate host.

This manual assumes that SeaTable Enterprise Edition is installed and is running.

## Installation

#### 1. Change the .env file

To install Collabora, include `collabora.yml` in the `COMPOSE_FILE` variable within your `.env` file. This instructs Docker to download the required images for Collabora.

Simply copy and paste (:material-content-copy:) the following code into your command line:

```bash
sed -i "s/COMPOSE_FILE='\(.*\)'/COMPOSE_FILE='\1,collabora.yml'/" /opt/seatable-compose/.env
```

#### Modify dtable_web_settings.py

Now execute the following command to add the required configuration to `dtable_web_settings.py`. You don't have to replace `${SEATABLE_SERVER_HOSTNAME}`. It will replaced automatically.

```bash
source /opt/seatable-compose/.env
echo -e "\n# collabora online" >> /opt/seatable-server/seatable/conf/dtable_web_settings.py
echo "ENABLE_COLLABORA = True" >> /opt/seatable-server/seatable/conf/dtable_web_settings.py
echo "COLLABORA_DISCOVERY_URL = 'https://${SEATABLE_SERVER_HOSTNAME}:6232/hosting/discovery'" >> /opt/seatable-server/seatable/conf/dtable_web_settings.py
```

#### Download collabora and restart

One more step is necessary to download the Collabora container and restart the SeaTable service.

```bash
cd /opt/seatable-compose
docker compose down
docker compose up -d
```

## Check if installation is complete

Wait for some seconds and then open `https://<your-seatable-url>:6232` and you should see simple an **OK**. This confirms that Collabora Online is up and running. Office documents that you double click in your base should be opened with Collabora Online in a new browser tab.

## Advanced: Custom settings

### Admin interface

Collabora Online provides an admin interface, which is disabled by default.
Add the following parameters to your `.env` file to activate it and adapt it to your needs.

```bash
COLLABORA_ADMIN=username
COLLABORA_PW=password
COLLABORA_ENABLE_ADMIN_CONSOLE=true
```

After restarting the Collabora container you can access the admin interface at `https://<your-seatable-url>:6232/browser/dist/admin/admin.html`.

### Activate File Logging

To activate File logging of Collabora Online you have to add the following parameter to your `.env` file:

```bash
COLLABORA_ENABLE_FILE_LOGGING=true
```

After a restart of the container the logs are written to `/opt/cool/logs/coolwsd.log`. To access this log file at the host system you have to create a folder and change the permission to 777.

```bash
mkdir /opt/collabora
chmod 777 /opt/collabora
```

Now create a `custom-collabora.yml` file with the following volume definition:

```yaml
services:
  collabora:
    volumes:
      - "${COLLABORA_PATH:-/opt/collabora}/logs:/opt/cool/logs/"
```

Specifying this override in a separate file and adding `custom-collabora.yml` to the `COMPOSE_FILE` variable inside your `.env` file ensures that your modifications are preserved across version upgrades of SeaTable.
You can read our [guide](../../configuration/customizations.md) for more information regarding this mechanism.

## Advanced: Collabora on a separate host and URL

### Install Collabora

Use the predefined yml files to install Collabora on a separate host. Your `.env` might look like

```bash
COMPOSE_FILE='caddy.yml,collabora.yml'
COMPOSE_PATH_SEPARATOR=','

SEATABLE_SERVER_HOSTNAME=<your-collabora-url>
COLLABORA_PORT=443
```

You'll also have to add an additional `custom-collabora.yml` file that contains the following override:

```yaml
services:
  collabora:
    environment:
      # Comma-separated list of domains that can access Collabora, e.g. https://cloud.seatable.io
      - aliasgroup1=""
```

Remember to add this `custom-collabora.yml` file to the `COMPOSE_FILE` variable.

### Configuration of SeaTable server

Now update the `dtable_web_settings.py` on your SeaTable Server.

You'll also have to configure the `COLLABORA_HOSTNAME` variable inside your `.env` file.
This will cause the `Content-Security-Policy` header returned by Caddy to contain the correct values for the Collabora hostname.

### Changing the Collabora domain or port

SeaTable caches the response of `COLLABORA_DISCOVERY_URL` in Redis for 7 days, independent of the configured URL. After changing the domain or port of your Collabora server, SeaTable therefore keeps using the old URLs.

!!! info "This behavior will be improved in a future version of SeaTable."

After updating `COLLABORA_DISCOVERY_URL`, clear the cached entries in Redis:

!!! warning "Collabora access tokens are deleted as well"

    These commands also delete all Collabora access tokens stored inside Redis.

```bash
docker exec -it redis bash

# Check for matching keys
redis-cli -a $REDIS_PASSWORD --scan --pattern ':1:wopi*'

# Delete all matching keys
redis-cli -a $REDIS_PASSWORD --scan --pattern ':1:wopi*' | xargs -r redis-cli -a $REDIS_PASSWORD del
```
