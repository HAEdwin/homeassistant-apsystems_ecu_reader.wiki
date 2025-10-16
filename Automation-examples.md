I collected some automations that might help you.

**Restart ECU-B or ECU-C**
This automation was build for ECU-B and/or ECU-R (2160) owners who use a smart-plug. 
When the cache-count is at a certain stage the smart-plug will turn off and turn on the ECU. You can simply copy this YAML script and paste it on the page where you started a new automation and adapt the values of the entities.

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