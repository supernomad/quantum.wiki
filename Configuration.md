| cli argument | environment variable | configuration file entry | default | usage |
|:------------:|:--------------------:|:------------------------:|:-------:|:-----:|
| `conf-file` | `QUANTUM_CONF_FILE` | `conf-file` | `""` | The `json` or `yaml` file to load configuration data from. |
| `interface-name` | `QUANTUM_INTERFACE_NAME` | `interface-name` | `"quantum%d"` | The name for the TUN interface that `quantum` will create. |
| `stats-window` | `QUANTUM_STATS_WINDOW` | `stats-window` | `5s` | The window of time used to calculate bandwidth and packet rates. | 
| `private-ip` | `QUANTUM_PRIVATE_IP` | `private-ip` | `""` | The static private ip address of this node, if this is not specified DHCP will be used to assign a private ip dynamically on startup. |