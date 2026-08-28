# Home Assistant sensor data contract

The widget requests one Home Assistant `sensor` entity through its package-owned
`sensor` provider. The integration discovers the provider through `widget.yml`;
it does not contain Sensor-specific data mapping.

The Liquid context has this shape:

```yaml
data:
  sensor:
    entity_id: sensor.living_room_temperature
    name: Living room temperature
    state: "21.7"
    unit: "°C"
    icon: mdi-thermometer
    updated_at: "08:15"
```

The provider follows Home Assistant's icon precedence:

1. entity registry icon;
2. state attribute icon;
3. Sensor device-class state/range/default icon resources;
4. `mdi:eye` fallback.

`icon` is normalized to a local Material Design Icons class such as
`mdi-thermometer`. The Renderer supplies the font locally, so the widget does
not download image or font resources.

`unit` comes from `unit_of_measurement`, `name` comes from `friendly_name`, and
`updated_at` is the entity's `last_changed` time in Home Assistant's local time
zone. `showEntityId` hides only the right side of the footer, while `showFooter`
hides the whole footer. Unknown and unavailable states use widget-owned
translations with English fallback.

Fixtures model this normalized provider result, not the complete Home Assistant
state object. Keeping fixtures at the provider boundary makes CLI and Home
Assistant renders deterministic.
