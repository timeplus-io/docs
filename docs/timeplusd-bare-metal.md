# Install timeplusd on Ubuntu bare metal

Install the `timeplusd` Linux x86-64 binary into standard system paths, configure the license, and start the server under the `proton` account.

| Attribute | Details |
| :--- | :--- |
| **Platform** | Ubuntu Server 22.04 or later (64-bit x86) |
| **Deployment** | Bare-metal server, single node |
| **Audience** | System administrators and platform operators |
| **Tested with** | `timeplusd` v3.4.1 on Ubuntu 22.04, with both license methods |

## Purpose and scope

This guide describes how to install `timeplusd`, the Timeplus SQL engine, on an Ubuntu bare-metal server with the `timeplusd install` command, activate a license (through local configuration files or the REST API), and start the server.

It does not cover cluster deployment, firewall configuration, TLS setup, external storage, or production sizing.

### When to use this guide

Most users should install the full Timeplus Enterprise package as described in [Deploy on Bare Metal](/bare-metal-install). That package runs `timeplusd` together with the web console, the application server and the connector service from the unpacked folder, and you manage the license with the web console or the [`timeplus license`](/cli-license) command.

Use the `timeplusd`-only path in this guide when you need only the SQL engine and want it installed into standard system paths and run under the `proton` account, with its binary in `/usr/bin`, its configuration in `/etc/timeplusd-server` and its data in `/var/lib/timeplusd`. Without the application server there is no web console or `timeplus license` command, so you activate the license with the configuration file or the REST API.

## Prerequisites

* An Ubuntu Server 22.04 or later host running on 64-bit x86 hardware.
* The Timeplus Enterprise package for Linux x86_64 (see [Get the timeplusd binary](#get-the-binary)).
* The license key text file and the corresponding `.lic` license file supplied for the deployment.
* A user account with `sudo` privileges.
* A maintenance window if installing on a host that already runs `timeplusd` or another service using the same ports or data paths.

:::warning
Protect license files as credentials. Do not include them in support bundles or source control.
:::

## Get the timeplusd binary {#get-the-binary}

Download the **Linux x86_64** bare metal package for the release you want from [Package Downloads](/release-downloads), then unpack it. For example, for v3.4.1:

```bash
curl -O https://d.timeplus.com/timeplus-enterprise-v3.4.1-linux-amd64.tar.gz
tar xzf timeplus-enterprise-v3.4.1-linux-amd64.tar.gz
cd timeplus/bin
```

The package unpacks into a `timeplus` folder. The `timeplusd` binary is `timeplus/bin/timeplusd`; this guide uses only that file.

If Timeplus support supplied a standalone `timeplusd` binary instead, copy it to the server, make it executable with `chmod +x`, and run the commands below from the directory that contains it.

## Install timeplusd

From the `timeplus/bin` directory, run the installer with elevated privileges:

```bash
sudo ./timeplusd install
```

The installer copies the binary to `/usr/bin`, so later commands can use `timeplusd` without a path.

When prompted, set the password for the `default` user and keep it in your organization's approved secrets-management system. If you set a password, the installer also asks whether the server should accept connections from the network; the default is localhost only.

The installer creates or configures the following resources:

| Resource | Installer behavior / location |
| :--- | :--- |
| **Binary** | `/usr/bin/timeplusd` |
| **Client command** | `/usr/bin/timeplusd-client` (symlink to `timeplusd`) |
| **Service account and group** | `proton:proton` |
| **Main configuration** | `/etc/timeplusd-server/config.yaml` |
| **User configuration** | `/etc/timeplusd-server/users.yaml` and `/etc/timeplusd-server/users.d/` |
| **Configuration overrides** | `/etc/timeplusd-server/config.d/` |
| **Data directory** | `/var/lib/timeplusd` |
| **Log directory** | `/var/log/timeplusd-server` |
| **Runtime/PID directory** | `/var/run/timeplusd-server` |

The installer also creates the `proton` system user and group if they do not already exist, sets resource limits for the `proton` user, creates the configuration and runtime directories, and applies ownership to the relevant paths.

A successful installation ends with the message "timeplusd has been successfully installed." followed by the commands to start the server and the client.

## Configure and activate the license

You can activate the license with either of the following methods:

* **Option A (file-based configuration):** Place the license files on disk and reference their paths in `/etc/timeplusd-server/config.yaml` before starting the server.
* **Option B (REST API activation):** [Start the server](#start-timeplusd) first, then submit the license files as a JSON payload through the REST API.

### Option A: configure the license from local files

#### Place the license files

Use the following destination paths, or update the configuration to match the approved paths used in your environment:

```text
/var/lib/timeplusd/license_key
/var/lib/timeplusd/license_file
```

The files must be readable by the `proton` service account and not readable by other users.

:::warning
Do not leave the license files in a user home directory such as `/home/<user>/Downloads`. Ubuntu 21.04 and later typically creates home directories with mode `750`, so the `proton` service account cannot traverse them. `timeplusd` then cannot read the license, even when the file itself is world-readable, and the log reports: `LicenseManager: Failed to load license from disk: what=filesystem error: in last_write_time: Permission denied`.
:::

Copy the license files to the destination paths with `install`, which sets the owner and a restrictive mode as part of the copy, so the copies are never readable by other users. Replace the placeholders with the actual file names:

```bash
sudo install -o proton -g proton -m 640 <license_key_file> /var/lib/timeplusd/license_key
sudo install -o proton -g proton -m 640 <license_file>.lic /var/lib/timeplusd/license_file
```

Verify that the service account can reach each file. In the `namei` output, every directory in the path must allow execute (`x`) access for `proton`, and the file itself must be readable:

```bash
sudo namei -l /var/lib/timeplusd/license_key
sudo namei -l /var/lib/timeplusd/license_file
```

#### Edit the main configuration

Edit `/etc/timeplusd-server/config.yaml` with administrator privileges, for example with `sudoedit`:

```bash
sudoedit /etc/timeplusd-server/config.yaml
```

Enable the `license` section and set the paths and values as shown:

```yaml
license:
  # Load license from disk when `key_path` and `file_path` are set.
  key_path: /var/lib/timeplusd/license_key
  file_path: /var/lib/timeplusd/license_file

  # License type (license, aws_marketplace)
  type: license

  # License validation interval
  validation_interval_milliseconds: 14400000
```

Preserve the YAML indentation. `14400000` milliseconds is 4 hours, which is also the default and the longest interval the server accepts; the shortest is 1 hour. Values outside that range are clamped.

When the server starts, it loads the license files and then checks them for changes every 10 minutes. If loading fails, for example because of file permissions, it tries again at the next check.

### Option B: activate the license with the REST API

As an alternative to configuring file paths in `config.yaml`, you can activate the license by sending a JSON payload to the `timeplusd` REST API after [starting the server](#start-timeplusd).

#### Generate the JSON payload

Run the following command to read the license key file and the `.lic` file into a JSON payload file, `license_payload.json`. The command runs in a subshell with `umask 077`, so the payload file is created readable by your user only. Replace the input file paths and the `created_by` value as appropriate for your deployment:

```bash
(
umask 077
python3 -c '
import json, sys
key, lic = sys.argv[1], sys.argv[2]
print(json.dumps({
 "is_trial": False,
 "created_by": "timeplus",
 "license_key": open(key).read(),
 "license_file": open(lic).read(),
}))' ./license_key.txt ./license.lic > ./license_payload.json
)
```

#### Submit the license payload

Make sure the server is running, then send a `POST` request with the payload to the `/proton/v1/licenses` endpoint. `curl` prompts for the password of the `default` user:

```bash
curl -sS -X POST 'http://localhost:3218/proton/v1/licenses' \
  -u default \
  -H 'Content-Type: application/json' \
  --data-binary @./license_payload.json
```

Once the license is accepted, delete the payload file:

```bash
rm ./license_payload.json
```

## Start timeplusd {#start-timeplusd}

After saving the configuration (Option A), or before activating the license through the REST API (Option B), start the server:

```bash
sudo timeplusd start
```

The server runs in the background under the `proton` service account and uses `/etc/timeplusd-server/config.yaml` as its configuration file. A successful start reports `Server started`.

:::note
The installer does not register a systemd (or other init) service. The server does not start automatically after a reboot; start it again with `sudo timeplusd start`. Use `sudo timeplusd restart` to restart a running server.
:::

## Connect with the client

Start the command-line client and log in with the password set for the `default` user:

```bash
timeplusd-client --password
```

## Post-installation checks

Before handing the system over for application use, confirm the following:

* The installer reported that `timeplusd` was successfully installed.
* The main configuration file exists at `/etc/timeplusd-server/config.yaml`.
* **(Option A)** The license key and `.lic` files exist at the paths configured in the `license` section, are stored outside user home directories, and are readable by the `proton` service account (verify with `namei -l`).
* **(Option B)** The REST API license activation call succeeded and the payload file has been removed.
* `sudo timeplusd start` reported `Server started`.
* `timeplusd-client` starts and an authorized user can log in.
* The license validation REST API reports `Pass` for each check, or you understand and accept any `Warn` result (see below).

To check license validation, call the REST API on port `3218`. `curl` prompts for the password of the `default` user:

```bash
curl localhost:3218/proton/v1/licenses/validation -u default
```

The response contains a `data` array with the most recent validation: the time it ran (`validated_at`) and a `validations` array with one entry per check. Which checks appear depends on the entitlements in your license. For example, a response from `timeplusd` v3.4.1 looks like this (the `request_id` value is shortened here):

```json
{
  "data": [
    {
      "validated_at": "2026-12-23T09:05:44.012Z",
      "validations": [
        {
          "type": "ExpireValidator",
          "value": "2027-01-31T00:00:00.000Z",
          "status": "Pass",
          "actual": "2026-12-23T09:05:44.012Z",
          "message": "Expiry validation passed."
        },
        {
          "type": "VersionValidator",
          "value": "3",
          "status": "Pass",
          "actual": "3",
          "message": "Version validation passed, license limitation is 3, current version is 3."
        },
        {
          "type": "CPUValidator",
          "value": "16",
          "status": "Warn",
          "actual": "24",
          "message": "Total CPU cores exceeded allowed number."
        },
        {
          "type": "UsageValidator",
          "value": "500.00",
          "status": "Pass",
          "actual": "21.99",
          "message": "Usage validation passed, license limitation is 500.00 GB, actual usage is 21.99 GB"
        }
      ]
    }
  ],
  "request_id": "<request-id>"
}
```

In each check, `value` is the limit from the license and `actual` is what the server measured. The `status` is one of:

* `Pass`: the check passed.
* `Warn`: the server logs `License violation: <message>` in its log and keeps running; nothing is blocked. In the example above, the host has 24 CPU cores but the license allows 16, so the CPU check returns `Warn`. Contact Timeplus if you need a license for more cores.
* `Block`: the server logs `Block data ingestion due to license violation: <message>`, rejects inserts into streams outside the `system` database, and rejects reads from external streams. For example, the expiry check returns `Warn` during the last 30 days before the license expires, and `Block` once it has expired.

When the checks pass, the server reports messages such as:

* `License ID is valid.`
* `Expiry validation passed.`
* `Version validation passed, license limitation is ..., current version is ....`
* `CPU validation passed.`
* `Usage validation passed, license limitation is ... GB, actual usage is ... GB`

If no license is installed, the response reports `License is not installed.`

:::info
The server validates the license shortly after a license is added, either loaded from disk or submitted through the REST API, and then again at the interval set by `validation_interval_milliseconds`. The validation API returns the most recent result, so a change you make between validations is reflected only after the next one.
:::

## Troubleshooting

| Symptom | Checks |
| :--- | :--- |
| **Installer reports an existing `proton` user or group** | This may be expected on a host where the account or group already exists. Confirm that the installer completes and that the account and group ownership is appropriate. |
| **Server does not start after configuration changes** | Review the YAML syntax and indentation, confirm that both license files exist at the configured paths, and check that the `proton` account can read them. |
| **Client cannot authenticate** | Confirm the `default` user password entered during installation. If no password was set, the installer output may mention an empty password; do not keep an empty password on a secured deployment. |
| **License is not loaded** | Verify the `key_path`, `file_path`, and `type` values (Option A), or check the HTTP status and response from the `/proton/v1/licenses` endpoint (Option B). Confirm file ownership and permissions, and review the `LicenseManager` messages in `/var/log/timeplusd-server`. |
| **Log shows "LicenseManager: Failed to load license from disk … Permission denied"** | Run `namei -l` on the configured license path and confirm that every directory in the path, not only the file, can be traversed by the `proton` service account. A source location such as `/home/<user>/Downloads` typically fails because the home directory is mode `750`. Copy the license files to the paths in [Place the license files](#place-the-license-files) as shown there. The server retries loading the files every 10 minutes; restart `timeplusd` to load them immediately, and confirm that the `LicenseManager` error no longer appears. |
| **License validation does not pass** | Call the validation REST API to see which check failed and its message. Review the `LicenseManager` messages in `/var/log/timeplusd-server` and confirm the `key_path`, `file_path`, and `type` values in the `license` section. |

## Installation layout reference

The default paths created or referenced by the installer are summarized below.

```text
Binary:                 /usr/bin/timeplusd
Client symlink:         /usr/bin/timeplusd-client
Main configuration:     /etc/timeplusd-server/config.yaml
User configuration:     /etc/timeplusd-server/users.yaml
User overrides:         /etc/timeplusd-server/users.d/
Server overrides:       /etc/timeplusd-server/config.d/
Data:                   /var/lib/timeplusd
Logs:                   /var/log/timeplusd-server
Runtime/PID:            /var/run/timeplusd-server
HTTP / REST API ports:  8123, 3218
```

## Out of scope

This guide covers a single-node installation. It does not cover service removal, upgrade, backup and restore, port exposure, firewall rules, TLS certificates, high availability, or systemd unit management.
