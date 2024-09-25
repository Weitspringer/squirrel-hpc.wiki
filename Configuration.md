# Squirrel 🐿️
To create the configuration, copy `config/squirrel_template.ini` and paste it as `squirrel.ini` in the same directory.
Some values are set by default, but you must adjust `squirrel.ini` to have a working configuration.

## InfluxDB
Configures the connection to InfluxDB.

```ini
[influxdb]
url = <host>
org = <org>
token = <token>

[influxdb.gci.history]
bucket = squirrel
measurement = electricity_maps
field = carbonIntensity
zone = DE

[influxdb.gci.forecast]
bucket = squirrel
measurement = forecast
field = carbonIntensity
zone = DE
```
- **url**: URL to the InfluxDB host, including the port. E.g., `<host>:1234`.
- **org**: InfluxDB organization (workspace for a group of users).
- **token**: InfluxDB API token.

The subsections `influxdb.gci.history` (grid carbon intensity history) and `influxdb.gci.forecast` (grid carbon intensity forecast) allow for configuration of how your data model for the respective data looks like. When you use the built-in forecasting method, you will need to configure `influx.gci.history`; otherwise, you will need to configure `influx.gci.forecast`.

## Forecasting
If you don't write forecasting data to InfluxDB, you can use the built-in forecasting based on the historical data from InfluxDB at the cost of performance. Set `use_builtin` to `False` when retrieving the forecast data from InfluxDB.
The number of forecasted days and the scheduling scope can also be adjusted here using `forecast_days` (should be less or equal to available forecasting data when using forecasting data from InfluxDB).
```ini
[forecast]
use_builtin = True
forecast_days = 1
[forecast.builtin]
lookback_days = 2
```

## Locals
Configures local paths. `viz_path` is the directory where Squirrel visualizations will be stored, and `schedule` is the path to the file where the scheduler state will be persisted. Please make sure that the parent directories exist. 

```ini
[local]
viz_path = viz
schedule = schedule.csv
; Comment out sinfo_json if you have access to `sinfo --json`
sinfo_json = src/sim/data/multi-node-cluster.json
```

# Slurm Cluster 🖥️
To create the configuration, copy `config/cluster_info_template.ini`and paste it as `cluster_info.ini` in the same directory.
The default values are for the simulations. You can adjust `cluster_info.ini` at will, depending on your needs.

## Add Node Information
The `nodes` section contains all node-related information.

Subsections for Specific Nodes:
* Each node is identified by its hostname (e.g., c1, c12, c2, g1), which are used as subsections of `nodes` (e.g., `nodes.c1`).
* Each node has subsections `gpus` and 'cpus` for GPU and CPU details. So far, we support the specification of CPU and GPU TDPs of a node.
```ini
[nodes.g1]
[nodes.g1.cpus]
TDP = 180
[nodes.g1.gpus]
TDP = 400
```

> [!TIP]
> Slurm's `sinfo --json` command provides you with a JSON output where you can see the hostname of each node.
> See [documentation](https://slurm.schedmd.com/sinfo.html)