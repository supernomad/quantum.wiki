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
### Configuration File
The `json` or `yaml` file to load configuration data from.

| cli | environment | config file | default |
|:---:|:-----------:|:-----------:|:-------:|
|`-c|--conf-file` | `QUANTUM_CONF_FILE` | `conf-file` | `""` |

### Device Name
The name for the local interface that `quantum` will create.

| cli | environment | config file | default |
|:---:|:-----------:|:-----------:|:-------:|
| `-i|--device-name` | `QUANTUM_DEVICE_NAME` | `device-name` | `"quantum%d"` |

### Workers
The number of worker threads to start within `quantum`.

| cli | environment | config file | default |
|:---:|:-----------:|:-----------:|:-------:|
| `-n|--workers` | `QUANTUM_WORKERS` | `workers` | `{number of cores}` |

### Private IP
The static private ip address of this node, if this is not specified DHCP will be used to assign a private ip dynamically on startup.

| cli | environment | config file | default |
|:---:|:-----------:|:-----------:|:-------:|
| `-ip|--private-ip` | `QUANTUM_PRIVATE_IP` | `private-ip` | `""` |

### Listen IP
The ip address of this node that `quantum` will listen for remote packets on, if this is not specified `quantum` will use the ip address on this node responsible for handling internet bound traffic.

| cli | environment | config file | default |
|:---:|:-----------:|:-----------:|:-------:|
| `-lip|--listen-ip` | `QUANTUM_LISTEN_IP` | `listen-ip` | `""` |

### Listen Address
The listen address to use for the udp socket that `quantum` relies on for receiving forwarded packets.

| cli | environment | config file | default |
|:---:|:-----------:|:-----------:|:-------:|
| `--listen-address` | `QUANTUM_LISTEN_ADDRESS` | `listen-address` | `"0.0.0.0"` |

### Listen Port
The udp port to use for the udp socket that `quantum` relies on for receiving forwarded packets.

| cli | environment | config file | default |
|:---:|:-----------:|:-----------:|:-------:|
| `--listen-port` | `QUANTUM_LISTEN_PORT` | `listen-port` | `1099` |

### Prefix
The prefix to use with in the backend datastore. This can be used to split up multiple networks running on the same datastore.

| cli | environment | config file | default |
|:---:|:-----------:|:-----------:|:-------:|
| `--prefix` | `QUANTUM_PREFIX` | `prefix` | `"quantum"` |

### Data Directory
The directory for `quantum` to use to store machine specific data and configuration.

| cli | environment | config file | default |
|:---:|:-----------:|:-----------:|:-------:|
| `--data-dir` | `QUANTUM_DATA_DIR` | `data-dir` | `"/var/lib/quantum"` |

### Sync Interval
The interval at which to resynchronize with the backend.

| cli | environment | config file | default |
|:---:|:-----------:|:-----------:|:-------:|
| `--sync-interval` | `QUANTUM_SYNC_INTERVAL` | `sync-interval` | `30s` |

### Refresh Interval
The interval at which to refresh the TTL on the local mapping.

| cli | environment | config file | default |
|:---:|:-----------:|:-----------:|:-------:|
| `--refresh-interval` | `QUANTUM_REFRESH_INTERVAL` | `refresh-interval` | `60s` |

### TLS Client Certificate
The TLS client certificate file to use for client verification by the backend datastore.

| cli | environment | config file | default |
|:---:|:-----------:|:-----------:|:-------:|
| `--tls-cert` | `QUANTUM_TLS_CERT` | `tls-cert` | `""` |

### TLS Client Key
The TLS client key file to use for client verification by the backend datastore.

| cli | environment | config file | default |
|:---:|:-----------:|:-----------:|:-------:|
| `--tls-key` | `QUANTUM_TLS_KEY` | `tls-key` | `""` |

### TLS CA Certificate
The TLS ca certificate file to use for backend datastore verification by the client.

| cli | environment | config file | default |
|:---:|:-----------:|:-----------:|:-------:|
| `--tls-ca-cert` | `QUANTUM_TLS_CA_CERT` | `tls-ca-cert` | `""` |

### TLS Skip Verification
Disable TLS verification of the backend datastore.

| cli | environment | config file | default |
|:---:|:-----------:|:-----------:|:-------:|
| `--tls-skip-verify` | `QUANTUM_TLS_SKIP_VERIFY` | `tls-skip-verify` | `false` |

### Datastore
The datastore type for `quantum` to use.

| cli | environment | config file | default |
|:---:|:-----------:|:-----------:|:-------:|
| `--datastore` | `QUANTUM_DATASTORE` | `datastore` | `"etcd"` |

### Datastore Endpoints
The datastore endpoints for `quantum` to use, in order to communicate with the configured backend type. This can be a comma delimited list of endpoints in the cluster.

| cli | environment | config file | default |
|:---:|:-----------:|:-----------:|:-------:|
| `--endpoints` | `QUANTUM_ENDPOINTS` | `endpoints` | `"127.0.0.1:2379"` |

### Datastore Username
The datastore username to use to authenticate with the backend.

| cli | environment | config file | default |
|:---:|:-----------:|:-----------:|:-------:|
| `--username` | `QUANTUM_USERNAME` | `username` | `""` |

### Datastore Password
The datastore password to use to authenticate with the backend.

| cli | environment | config file | default |
|:---:|:-----------:|:-----------:|:-------:|
| `--password` | `QUANTUM_PASSWORD` | `password` | `""` |
