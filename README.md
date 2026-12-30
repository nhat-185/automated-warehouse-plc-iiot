# Automated warehouse control with Siemens S7-1500

*Individual project · Ho Chi Minh City University of Technology (HCMUT), VNU-HCM · 2026*

I built a 54-bin storage and retrieval simulation in Factory I/O and programmed the handling sequence in TIA Portal V17. The operator selects a bin in Node-RED. The PLC controls the simulated equipment, and Node-RED uses the bin status reported by the PLC to update GreaterWMS.

<p align="center">
  <a href="docs/factory-io-warehouse.png">Factory I/O scene</a> ·
  <a href="docs/dashboard-control.png">Operator controls</a> ·
  <a href="docs/dashboard-overview.png">Bin occupancy</a> ·
  <a href="docs/dashboard-inventory.png">Inventory dashboard</a>
</p>

## Storing a pallet in bin 12

Selecting **12** under **Store Slot** saves the selection locally. The PLC receives a command only when the operator presses **STORE**. This keeps the request separate from the occupancy report.

1. Node-RED publishes `12` to `factoryio/warehouse/cmd/store`.
2. The PLC runs the storage sequence in Factory I/O. A status message of `12,0` tells Node-RED that bin 12 is occupied.
3. Node-RED maps slot 12 to bin `A010112` and sends a `PUT` request to `/binset/21/` with `empty_label` set to `false`.

The different numbers matter when setting up a new database. In the demo dataset, slots 1–3 use their slot number as the database ID. Slots 4–54 use the slot number plus nine. The mapping appears in both the status decoder and the reset function.

## MQTT interface

The [PLC S7 tab](node-red/warehouse-flows.json) uses plain text payloads. Slot numbers run from 1 to 54.

| Topic | Publisher | Example payload | Meaning |
|---|---|---|---|
| `factoryio/warehouse/cmd/system` | Node-RED | `START` or `STOP` | Start or stop the sequence |
| `factoryio/warehouse/cmd/store` | Node-RED | `12` | Store in bin 12 |
| `factoryio/warehouse/cmd/retrieve` | Node-RED | `12` | Retrieve from bin 12 |
| `factoryio/warehouse/bin_status` | PLC | `12,0` or `12,1` | Bin 12 is occupied (0) or empty (1) |

The store and retrieve controls keep separate selections. Each defaults to bin 1 if no slot has been selected.

## Inventory updates

The **General** and **Display detail** tabs query GreaterWMS every five seconds. The first shows occupied and empty bin counts. The second combines paginated responses from `/stock/list/`, `/stock/bin/` and `/binset/` for the inventory tables.

An occupied bin triggers a stock update through `/stock/bin/plc_update/` when the bin update response includes a bin name and `empty_label: false`. The demo assigns one unit of `A000036` to each occupied bin. The PLC reports occupancy only, so the system cannot identify which product is on a pallet.

[View the corresponding GreaterWMS records](docs/greaterwms-inventory.png)

> **Reset affects inventory.** The **RESET WAREHOUSE** button sends 54 bin updates and a separate request to `/stock/bin/reset/`. Use a disposable GreaterWMS dataset and check the bin IDs before testing this command.

## Project files and setup

| File | Setup |
|---|---|
| [Factory I/O scene](factory-io/New.factoryio) | Open the scene and match its driver and I/O assignments to the PLC configuration. |
| [S7-1500 project](plc/Automated_Warehouse_PLC_S7-1500.zap17) | Retrieve the archive in TIA Portal V17. Check the [MQTT configuration](docs/tia-portal-mqtt.png) against your broker settings. |
| [Node-RED export](node-red/warehouse-flows.json) | Import the JSON, configure the broker and replace the local API settings before deploying. |

The Node-RED export lists `node-red-dashboard` 3.6.6, `node-red-node-ui-table` 0.4.5 and `node-red-contrib-s7` 3.1.3. The command and status nodes use MQTT at QoS 0.

The MQTT broker and GreaterWMS backend run separately. The export references a local API at `127.0.0.1:8008`. Check that your backend supports the stock update and reset routes, configure credentials locally and verify the bin mapping before enabling writes.

For a first test, pick an empty bin, store one pallet and retrieve it from the same bin. Check the status messages against the next dashboard refresh. The expected state sequence is empty (1), occupied (0), then empty (1).

All tests used simulated equipment in Factory I/O.
