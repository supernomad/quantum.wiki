## Hierarchy and Precedence
The precedence of the configuration methods is as follows:

- Cli arguments override their corresponding environment variables, configuration file entries, and defaults
- Environment variables override their corresponding configuration file entries and defaults
- Configuration file entries override their corresponding defaults

The naming of the environment variables and configuration file entries are all based on the cli argument names:

- Environment variables replace the prefixed `-` or `--` with `QUANTUM_`, replace any internal `-` with `_`, and convert the case to all upper for each cli argument.
  - Example: `conf-file` converts to `QUANTUM_CONF_FILE` and `tls-skip-verify` converts to `QUANTUM_TLS_SKIP_VERIFY`.
- Configuration file entries take the form of a flat `yaml` or `json` object, and drop the prefixed `-` or `--` from each cli argument.
  - Example files:

    ``` yaml
    ---
    conf-file: "/etc/quantum/quantum.conf"
    public-ip: 1.1.1.1
    ```

    ``` json
    {
        "conf-file": "/etc/quantum/quantum.conf",
        "public-ip": "1.1.1.1"
    }
    ```

## Listing of all configuration options
There a few catagories of configuration within `quantum` general, datastore, dtls, stats, and network.

### General
The general configuration options manage the different low level operating semantics of `quantum`. These include options like networking configuration and plugins to enable.

#### Configuration File
The `json` or `yaml` file to load configuration data from.

| cli short | cli long | environment | config file | default |
|:---------:|:--------:|:-----------:|:-----------:|:-------:|
| `-c` | `--conf-file` | `QUANTUM_CONF_FILE` | `conf-file` | `""` |

#### Device Name
The name for the local interface that `quantum` will create.

| cli short | cli long | environment | config file | default |
|:---------:|:--------:|:-----------:|:-----------:|:-------:|
| `-i` | `--device-name` | `QUANTUM_DEVICE_NAME` | `device-name` | `"quantum%d"` |

#### Workers
The number of worker threads to start within `quantum`.

| cli short | cli long | environment | config file | default |
|:---------:|:--------:|:-----------:|:-----------:|:-------:|
| `-n` | `--workers` | `QUANTUM_WORKERS` | `workers` | `{number of cores}` |

#### Private IP
The static private ip address of this node, if this is not specified DHCP will be used to assign a private ip dynamically on startup.

| cli short | cli long | environment | config file | default |
|:---------:|:--------:|:-----------:|:-----------:|:-------:|
| `-ip` | `--private-ip` | `QUANTUM_PRIVATE_IP` | `private-ip` | `""` |

#### Listen IP
The ip address of this node that `quantum` will listen on for remote packets, if this is not specified `quantum` will use the ip address on this node responsible for handling internet bound traffic.

| cli short | cli long | environment | config file | default |
|:---------:|:--------:|:-----------:|:-----------:|:-------:|
| `-lip` | `--listen-ip` | `QUANTUM_LISTEN_IP` | `listen-ip` | `""` |

#### Listen Port
The port that `quantum` will listen on for remote packets.

| cli short | cli long | environment | config file | default |
|:---------:|:--------:|:-----------:|:-----------:|:-------:|
| `-p` | `--listen-port` | `QUANTUM_LISTEN_PORT` | `listen-port` | `1099` |

#### Public IPv4 Address
The public IPv4 address to advertise to the `quantum` cluster, if this is not specified `quantum` will use the ip address on this node responsible for handling IPv4 internet bound traffic.

| cli short | cli long | environment | config file | default |
|:---------:|:--------:|:-----------:|:-----------:|:-------:|
| `-4` | `--public-v4` | `QUANTUM_PUBLIC_V4` | `public-v4` | `""` |

#### Disable IPv4
Disable public IPv4 networking within `quantum`, if this is specified `-4|--public-v4` is ignored and the local node will not be able to communicate over IPv4 networking channels.

| cli short | cli long | environment | config file | default |
|:---------:|:--------:|:-----------:|:-----------:|:-------:|
| `-d4` | `--disable-v4` | `QUANTUM_DISABLE_V4` | `disable-v4` | `false` |

#### Public IPv6 Address
The public IPv6 address to advertise to the `quantum` cluster, if this is not specified `quantum` will use the ip address on this node responsible for handling IPv6 internet bound traffic.

| cli short | cli long | environment | config file | default |
|:---------:|:--------:|:-----------:|:-----------:|:-------:|
| `-6` | `--public-v6` | `QUANTUM_PUBLIC_V4` | `public-v6` | `""` |

#### Disable IPv6
Disable public IPv6 networking within `quantum`, if this is specified `-6|--public-v6` is ignored and the local node will not be able to communicate over IPv6 networking channels.

| cli short | cli long | environment | config file | default |
|:---------:|:--------:|:-----------:|:-----------:|:-------:|
| `-d6` | `--disable-v6` | `QUANTUM_DISABLE_V4` | `disable-v6` | `false` |

#### Data Directory
The directory for `quantum` to use to store machine specific data and configuration.

| cli short | cli long | environment | config file | default |
|:---------:|:--------:|:-----------:|:-----------:|:-------:|
| `-d` | `--data-dir` | `QUANTUM_DATA_DIR` | `data-dir` | `"/var/lib/quantum"` |

#### PID File
The file path for `quantum` to write PID information to.

| cli short | cli long | environment | config file | default |
|:---------:|:--------:|:-----------:|:-----------:|:-------:|
| `-pf` | `--pid-file` | `QUANTUM_PID_FILE` | `pid-file` | `"/var/run/quantum.pid"` |

#### Plugins
A comma delimited list of plugins to enable within `quantum`.

##### Available plugins
- encryption
  - Encrypt incoming and outgoing packets.
- compression
  - Compress incoming and outgoing packets.

| cli short | cli long | environment | config file | default |
|:---------:|:--------:|:-----------:|:-----------:|:-------:|
| `-x` | `--plugins` | `QUANTUM_PLUGINS` | `plugins` | `""` |

### Datastore
The datastore configuration options manage how `quantum` interacts with the key/value datastore.

#### Datastore Prefix
The prefix to use within the key/value datastore. This can be used to split up multiple networks running on the same datastore, and/or separate `quantum` configuration from other data stored within the datastore.

| cli short | cli long | environment | config file | default |
|:---------:|:--------:|:-----------:|:-----------:|:-------:|
| `-pr` | `--datastore-prefix` | `QUANTUM_DATASTORE_PREFIX` | `datastore-prefix` | `"quantum"` |

#### Datastore Sync Interval
The interval at which to resynchronize with the backend.

| cli short | cli long | environment | config file | default |
|:---------:|:--------:|:-----------:|:-----------:|:-------:|
| `-si` | `--datastore-sync-interval` | `QUANTUM_DATASTORE_SYNC_INTERVAL` | `datastore-sync-interval` | `60s` |

#### Datastore Refresh Interval
The interval at which to refresh the TTL on the local mapping.

| cli short | cli long | environment | config file | default |
|:---------:|:--------:|:-----------:|:-----------:|:-------:|
| `-ri` | `--datastore-refresh-interval` | `QUANTUM_DATASTORE_REFRESH_INTERVAL` | `datastore-refresh-interval` | `120s` |

### Datastore Endpoints
The datastore endpoints for `quantum` to use, in order to communicate with the configured backend type. This can be a comma delimited list of endpoints in the cluster.

| cli short | cli long | environment | config file | default |
|:---------:|:--------:|:-----------:|:-----------:|:-------:|
| `-e` | `--datastore-endpoints` | `QUANTUM_DATASTORE_ENDPOINTS` | `datastore-endpoints` | `"127.0.0.1:2379"` |

#### Datastore Username
The datastore username to use to authenticate with the backend.

| cli short | cli long | environment | config file | default |
|:---------:|:--------:|:-----------:|:-----------:|:-------:|
| `-u` | `--datastore-username` | `QUANTUM_DATASTORE_USERNAME` | `datastore-username` | `""` |

#### Datastore Password
The datastore password to use to authenticate with the backend.

| cli short | cli long | environment | config file | default |
|:---------:|:--------:|:-----------:|:-----------:|:-------:|
| `-pw` | `--datastore-password` | `QUANTUM_DATASTORE_PASSWORD` | `datastore-password` | `""` |

#### Datastore TLS Skip Verification
Disable TLS verification of the backend datastore.

| cli short | cli long | environment | config file | default |
|:---------:|:--------:|:-----------:|:-----------:|:-------:|
| `-tsv` | `--datastore-tls-skip-verify` | `QUANTUM_DATASTORE_TLS_SKIP_VERIFY` | `datastore-tls-skip-verify` | `false` |

#### Datastore TLS CA Certificate
The TLS ca certificate file to use for backend datastore verification by the client.

| cli short | cli long | environment | config file | default |
|:---------:|:--------:|:-----------:|:-----------:|:-------:|
| `-tca` | `--datastore-tls-ca-cert` | `QUANTUM_DATASTORE_TLS_CA_CERT` | `datastore-tls-ca-cert` | `""` |

#### Datastore TLS Client Certificate
The TLS client certificate file to use for client verification by the backend datastore.

| cli short | cli long | environment | config file | default |
|:---------:|:--------:|:-----------:|:-----------:|:-------:|
| `-tc` | `--datastore-tls-cert` | `QUANTUM_DATASTORE_TLS_CERT` | `datastore-tls-cert` | `""` |

#### Datastore TLS Client Key
The TLS client key file to use for client verification by the backend datastore.

| cli short | cli long | environment | config file | default |
|:---------:|:--------:|:-----------:|:-----------:|:-------:|
| `-tk` | `--datastore-tls-key` | `QUANTUM_DATASTORE_TLS_KEY` | `datastore-tls-key` | `""` |
