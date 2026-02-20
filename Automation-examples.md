I collected some automations that might help you. The YAML scripts can be copied to the clipboard and simply pasted in the screen where you started a new automation (just press Ctrl+V there). Then you can use the UI of edit the YAML to adapt it to your own entities/devices.

## Restart ECU-B or ECU-C

This automation was build for ECU-B and/or ECU-R (2160) owners who use a smart-plug to restart the ECU when it repeatedly refuses connections. 
When the cache-count is at a certain stage the smart-plug will turn the ECU off and on again after 15 seconds.

    alias: Reboot ECU-B when needed
    description: ""
    triggers:
      - trigger: numeric_state
        entity_id:
          - sensor.ecu_216300123456_using_cache_counter
        above: 2
    conditions: []
    actions:
      - action: switch.turn_off
        metadata: {}
        data: {}
        target:
          entity_id: switch.smartplug_ecu
      - action: persistent_notification.create
        metadata: {}
        data:
          message: ECU-B is being restarted
      - delay:
          hours: 0
          minutes: 0
          seconds: 15
          milliseconds: 0
      - action: switch.turn_on
        metadata: {}
        data: {}
        target:
          entity_id: switch.smartplug_ecu
    mode: single

## Grid Zero Control

This automation was build for ECU-R-Pro (2162) and ECU-C owners who have a DSMR entity. It consists out of a custom made sensor and an automation but might need some customization to suit your needs because it was not fully tested in summer yet. What it does:
* Runs every 5 seconds

* Keeps grid power between −50 W and +50 W

* Adjusts inverter output in small steps

* Both inverters always get the same power

* Never exceeds 20–500 W

* Automatically reduces output when exporting

This avoids oscillation and works well with real-world meter latency.

> [!IMPORTANT]
> **Flash Endurance** 
> For the EZ series microinverters there has been a discussion about the inverter’s lifetime being shortened when using the output_limit setting
> excessively. APsystems officially confirmed this while also acknowledging that newer hardware versions don’t have this issue, while older ones should  be updated at most every 300 seconds. Newer inverters have a serial number starting with Ex701 and thus aren’t at risk of flash wear when setting the output_limit more frequently than every 300 seconds. I don't know if this also counts for the Zigbee based microinverters but I'd recommend updating at most every 300 seconds.

### Helper (recommended but optional) Create one helper to store the current target inverter power:

    input_number:
      inverter_target_power:
        name: Inverter Target Power
        min: 20
        max: 500
        step: 5
        unit_of_measurement: W

### Custom sensor

    - sensor:
        - name: "Power usage"
          unique_id: my_power_usage
          unit_of_measurement: "W"
          state: >
            {{ states('sensor.electricity_meter_power_consumption')|int(0)
               - states('sensor.electricity_meter_power_production')|int(0) }}

### Automation

    alias: Grid Zero Control
    mode: single
    trigger:
      - platform: time_pattern
        seconds: "/5"

    variables:
      power: "{{ states('sensor.power_usage') | int(0) }}"
      deadband: 50
      step: 20
      current: "{{ states('input_number.inverter_target_power') | int(0) }}"

    action:
      - choose:
          # Importing from grid → increase inverter output
          - conditions:
              - condition: template
                value_template: "{{ power > deadband }}"
            sequence:
              - service: input_number.set_value
                data:
                  entity_id: input_number.inverter_target_power
                  value: "{{ [current + step, 500] | min }}"

          # Exporting to grid → reduce inverter output
          - conditions:
              - condition: template
                value_template: "{{ power < -deadband }}"
            sequence:
              - service: input_number.set_value
                data:
                  entity_id: input_number.inverter_target_power
                  value: "{{ [current - step, 20] | max }}"

      # Apply target power equally to both inverters
      - service: number.set_value
        data:
          entity_id:
            - number.inverter_{inverter-ID}_maxpwr
            - number.inverter_{inverter-ID}_maxpwr
          value: "{{ states('input_number.inverter_target_power') | int(0) }}"


> [!NOTE]
> To complement this automation solution, there's also a hardware-based solution: connecting a CHINT meter to the ECU's RS485 port.
> A compatibility table is shown below (info provided by APsystems).

ECU Type | Firmware
-- | --
ECU-C variants | > 1.1.2
ECU-R (2160) | >= 1.3.6
ECU-R-Pro (2162) | >= 2.1.11

When a CHINT meter (table below) is attached to the RS485 port of the ECU, the EMA Manager app will detect it from ECUs feedback and enable options to configure the meter.

Type | Model | Phases
-- | -- | --
1101 | DDSU666-5(80)A | Single
1102 | DDSU666-100A/40mA | Single
1103 | DDSU666-1.5(6)A | Single (CT ratio configurable)
1301–1304 | DTSU666 variants | Three-phase
1305–1306 | DSSU666 variants | Three-phase
1201–1202 | DTSU666 120/240V variants | Three-phase (US)

USA: [APsystems FileCloud](https://apsystems.filecloudonline.com/url/vebdnuzeneiwnn6s)
EU: [APsystems FileCloud](https://apsystems.filecloudonline.com/url/muvftuuikzikcf33)
