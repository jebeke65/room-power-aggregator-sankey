# Room Power Aggregator Sankey (Lovelace plugin)

This is a **HACS Lovelace plugin** that adds **two helper cards** for the MindFreeze `ha-sankey-chart` card,
generating Sankey topology automatically from your `room_power_aggregator` sensors.

## What you get

- `custom:sankey-chart-tree`  
  Reads a `graph` attribute (`nodes` + `links`) from a sensor and auto-builds MindFreeze `sections` + `children`.

- `custom:sankey-chart-tree-4col`  
  Builds **4 columns** automatically: **Supply → Consume → Rooms → Devices**  
  - Column 1 + 2 configurable (`sources.supply`, `sources.consume`)  
  - Rooms auto-detected (`*_power_total`) from your aggregator tree sensor  
  - Devices auto-detected from each room sensor attribute `source_entities`  
  - Device color inherits the room color  
  - Safari-safe (clones frozen config objects)

## Prerequisites

Install **MindFreeze ha-sankey-chart** via HACS first.

## Install (HACS)

1. HACS → Frontend → “+ Explore & Download Repositories”
2. Add this repository as a **custom repository** (category: **Lovelace**)
3. Download
4. Settings → Dashboards → Resources: add (type: JavaScript module)

   - `/hacsfiles/room-power-aggregator-sankey/room-power-aggregator-sankey.js`

## Example (4 columns)

```yaml
type: custom:sankey-chart-tree-4col
tree_entity: sensor.room_power_sankey_tree
tree_attribute: graph

sources:
  supply:
    - entity_id: sensor.solar_production
      name: Solar
      color: yellow
    - entity_id: sensor.p1_meter_3c39e723fa3c_active_power
      name: Net
      color: red
    - entity_id: sensor.battery_discharge
      name: Battery discharge
      color: green

  consume:
    - entity_id: sensor.all_rooms_power_total
      name: House consumption
      is_house: true
    - entity_id: sensor.battery_charge
      name: Battery charge

sankey:
  title: Auto Sankey (4 cols)
  layout: horizontal
  height: 500
  show_names: true
  show_states: true
  show_units: true
  round: 0
  unit_prefix: ""
  min_box_size: 3
  min_box_distance: 4
  min_state: 0
```

## Screenshots

![4-col illustration](docs/sankey-4col-illustration.png)

> Note: illustration only. Your live diagram will reflect your sensors and current wattage.

## Releases

This repo follows **Semantic Versioning** (`vMAJOR.MINOR.PATCH`).

- Tag a release like `v1.0.0`
- HACS will pick it up automatically.

