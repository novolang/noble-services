# Modules, configuration and the policy hooks

`noble-services` is the generic GATT service half of the noble stack: the services a Peripheral exposes and the Collector
side that reads them from a peer, written over the Host of `noble`.  It holds no register, no codec and no Controller code.

## What it reads

| Package | What the services take from it |
|---|---|
| `noble` | the link table (`links`), the GATT server and client (`gatt_server`, `gatt_client`), ATT (`att`), the profile builder, the notification helper, the byte encodings and the shared control steps (`profile_builder`, `notify`, `wire`, `control_common`), and the L2CAP credit based channels (`l2cap_coc`) the Object Transfer Service moves its objects through |

No module of `noble` imports a module of this package, and the services import no module of `noble-audio`;
`tests/orbit/test_ble_core_imports_no_extension.sh` in the repository holds both rules.

## The services

1. **Device Information, Battery.**  `device_information` is the Device Information Service with its characteristics in
   fixed order, `dis_policy` adds the product's strings and the rules the stack keeps (UTF-8, the length of the System ID and
   the PnP ID), `battery` is the Battery Service, and `bas_policy` adds several instances and the policy that names their
   levels.  `device_information_client` and `battery_client` read them.
2. **HID.**  `hid` is the HID Service, and `hogp` is HID over GATT: the Report Map, the reports and the boot reports, the
   Protocol Mode of each connection, and the host's writes that the product's policy answers.
3. **Health.**  `heart_rate`, `health_thermometer`, `blood_pressure`, `pulse_oximeter`, `glucose` and `cgm` are the health
   services, `racp` the Record Access Control Point the glucose, continuous glucose monitoring and insulin delivery services share, `generic_health_sensor` the Generic Health
   Sensor Service, and `insulin_delivery` with `insulin_delivery_history` and `insulin_delivery_command` the Insulin Delivery
   Service in its three families.
4. **Sports, fitness and sensing.**  `cycling_power`, `cycling_speed_cadence`, `running_speed_cadence`, `fitness_machine`,
   `physical_activity_monitor`, `weight_scale`, `body_composition`, `location_navigation`, `environmental_sensing` and
   `user_data`.  `sensor_control` holds what the Cycling Speed and Cadence, Cycling Power and Running Speed and Cadence
   services share, and `sensor_client` the client session the sensor clients use.
5. **Connection services.**  `current_time`, `link_loss`, `tx_power`, `bond_management` and `reconnection_configuration`.
6. **Object Transfer.**  `object_transfer` is the service, `object_channel` moves the objects through an L2CAP LE Credit Based
   channel, `object_list` is the list of objects, `object_store` declares the store a product supplies and holds an in-memory
   store, and `object_transfer_client` is the client.
7. **Nordic UART.**  `nordic_uart` is the Nordic UART Service.
8. **Ranging.**  `ranging_data` is the Ranging Data Body of one Channel Sounding procedure, cut into the segments of Real-time and
   On-demand Ranging Data and put together again; `ranging_service` is the Ranging Service (0x185B) of RAS 1.0 on the server side;
   `ranging_client` is the Ranging Requester's session over `sensor_client`; `ranging_profile` holds the procedures RAP 1.0 adds
   (the Responder, the Requester's checks and the pairing of the two results).  The server stores bodies on the heap, up to
   `max_bodies`; Set_Filter is not supported.  `planning/BLE-CS-HOST.md` has the state of each characteristic.
9. **Firmware update.**  `smp_gatt` is the SMP service of MCUmgr (8D53DC1D-1DB7-4CD3-868B-8A527460AA84), the transport of nRF Connect Device
   Manager, `mcumgr` and `smpmgr`.  A request is written to its one characteristic without response, in pieces of ATT_MTU - 3 bytes that the
   Data Length in the header of the first puts together, and the response comes back in notifications of the same size.  The service
   reassembles nothing itself: it hands each byte to the product's `SmpEngine` (the server, which owns the request buffer and the queue of the responses that wait,
   `smp_buf_bytes` each), asks it to answer a request that is whole, and sends the bytes of the responses, oldest first, so that a client
   that keeps several requests in flight gets each answered in order.  The characteristic is bound to a
   function, so the product's policy gives `on_write` to the service; `set_mtu` and `peer` let the product tell the service the link's
   ATT_MTU.  A reset request resets the device 200 ms after its response is queued, and a request that stops arriving is dropped after 3 s.
   `value_fits` is the condition on the `[noble]` section that `attach` checks: a value of the Host holds a piece of the largest ATT_MTU
   (`att_value_bytes` at least `max_att_mtu` - 3).  `smp_gatt_client` is the Central's side for a PC (`open`, `send`, `receive`).
   `orbit/noble-examples/pc/fota_product.nv` is a product with the service over `mcumgr-nv` and the bootloader of `orbit/novoboot`.

10. **An octet stream.**  `stream_gatt` (7A3B0001-5C2D-4E1F-9A8B-6D4C3E2F1A00) carries the octets of a byte-oriented protocol, with the shape of
    `smp_gatt` and no engine: one characteristic that the client writes without response and that notifies.  The product's `StreamPort`
    takes the octets of each write (`port_rx`, false when it has no room: the octet is dropped and counted) and holds the octets that wait
    to be sent (`port_tx_len`, `port_tx_byte`, `port_tx_drop`); the service queues them as notifications of ATT_MTU - 3 bytes, oldest first,
    while the client has subscribed and the Host's backlog is under `BACKLOG_PIECES` (2).  A write has no flow control; a notification has
    the Host's credits: the product reads `ble.tx_backlog(svc.peer())` before each turn and tells the service with `set_backlog`.  The
    characteristic is bound to a function, as `smp_gatt`'s is, so the product's policy gives `on_write` to the service, and `set_mtu` and
    `peer` let the product tell it the link's ATT_MTU.  `stream_gatt_client` is the Central's side for a PC: `open` finds the service,
    settles the ATT_MTU and subscribes, and `service` is one turn of the stream over a port of the program's.  `value_fits` is as for
    `smp_gatt`.  `ros2-nv` carries the framed session of Micro XRCE-DDS on it (the `ros2` examples of the package noble-examples).

Every `<service>_client` module is the Collector side of the service of the same name.

## Policy hooks

A service that has a decision for the product asks a policy trait: `DisPolicy` for the Device Information strings and
who may read them, `BasPolicy` for the Battery levels, `HogpPolicy` for the host's writes of the Protocol Mode, the control
point and the output reports.  A program passes its own implementation of the trait when it adds the service.

## Configuration

The schema is the `[config.<key>]` tables of `novo.toml`: `max_dis_octets` is the longest string value of the Device
Information Service, `max_hid_reports` and `max_hid_map_octets` size the HID Service, and `max_profiles_btp` is the switch
the BTP session of `orbit/ble` turns on when it holds the three services.  The number of Battery Service instances,
`max_bas`, multiplies `max_connections` and a cost formula reads only the keys of its own schema, so `max_bas` is a key of
the `[noble]` section and the sources read it as `noble.CONFIG.MAX_BAS`.  It moves to this schema when a formula can read the
keys of another package.

`services_budget` adds up the storage of the keys of this schema and holds the sum to the total `novo config explain`
prints.  The RAM the board leaves the Host (`host_budget_bytes`) is a key of `orbit/ble`, which adds the storage of this
package to the sums of the packages `noble` and `noble-audio`.  `configs/<profile>.toml` are the profiles the package's tests
run under; the same names exist in `orbit/ble/configs/`, whose `[noble]` and `[noble-services]` sections equal these, and
`tests/orbit/test_ble_config_equals_limits.sh` checks the two.

## The public surface

`orbit/ble` (the BTP faces, the soak and chip images, the PC Hosts) names 32 items of the package across the package boundary;
they are `pub`, each with a doc comment, and every other item is private.  `novo doc` prints them: `hogp` (12), `bas_policy` (8),
`dis_policy` (5), `hid` (4) and `device_information` (3).  The other modules are private to the package until an in-tree consumer names them.

## Tests

The unit tests of a module are the suite `tests/<module>_tests.nv`, which `novo test tests/<module>_tests.nv` runs; `src/`
holds none.  A suite sees the private names of the package, so it names a module's helpers directly.  A fixture that the
suites of two modules share stays in `src/` under a heading that says so, because a suite cannot import another suite
(`object_transfer` holds the rig that `object_channel_tests` and `object_transfer_client_tests` build their servers from).
