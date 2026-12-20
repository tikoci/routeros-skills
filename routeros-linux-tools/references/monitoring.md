# Monitoring: SNMP, syslog, NetFlow, MQTT

Recipes for the monitoring rows of [the lookup](../SKILL.md#monitoring).
Placeholders: `<linux-ip>` and `<router-ip>`. Ports marked "in the run" are
the values the run chose; RouterOS lets you set them.

**Tested on.** RouterOS 7.25.3 x86_64 CHR, with the `iot` package for MQTT.
Linux tools from Debian trixie (net-snmp, socat, nfdump 1.7.5, TShark
4.4.19, mosquitto clients; `amqtt` through `uvx`) in a container on another
CHR, one routed hop from the router, run as a plain user unless a recipe
says otherwise. All in one scripted run: [transcript][u].

## Contents

- SNMP get and walk
- SNMP trap
- Syslog
- NetFlow v9
- MQTT
- Not run

## SNMP get and walk

1. **RouterOS.** `/snmp/set enabled=yes` (the default community is
   `public`; change it outside a lab).
2. **Linux.**

   ```sh
   snmpwalk -v2c -c public -t 3 <router-ip> 1.3.6.1.2.1.1
   snmpget  -v2c -c public -t 3 <router-ip> 1.3.6.1.2.1.1.5.0
   ```

3. **Verify.** `sysDescr.0` reads `RouterOS CHR 7.25.3` (on a CHR),
   `sysObjectID.0` is `1.3.6.1.4.1.14988.1` (MikroTik's enterprise),
   `sysName.0` is the router's identity.
4. **Clean up.** `/snmp/set enabled=no` if you turned it on.

**Source.** [transcript][u-snmp]; [commands][u-snmp-sh].

## SNMP trap

**Needs.** A listener on UDP 162: RouterOS's `/snmp` has `trap-target` but
no trap port setting, so the receiver needs the port < 1024 privilege. As a
plain user, `socat` failed with `bind(…0.0.0.0:162): Permission denied`.

1. **Linux.** Start the receiver first (as root, or with the port
   privilege). The run used `socat` to keep the datagram; `snmptrapd` is the
   usual daemon but wasn't run.

   ```sh
   timeout 30 socat -u UDP-RECV:162 OPEN:trap.bin,creat
   ```

2. **RouterOS.**

   ```routeros
   /snmp/set enabled=yes trap-target=<linux-ip> trap-version=2 trap-community=public
   /snmp/send-trap oid=1.3.6.1.4.1.14988.77 type=string value=test-trap
   ```

3. **Verify.** Decode the datagram (any user):

   ```sh
   od -Ax -tx1 -v trap.bin | text2pcap -q -u 1000,162 - trap.pcap
   tshark -r trap.pcap -T fields -e snmp.community -e snmp.name -e snmp.value.octets
   ```

   The run showed community `public`, the varbinds `sysUpTime.0`,
   `snmpTrapOID.0`, `snmpTrapAddress.0` and the sent OID, and the value
   `test-trap` in hex.
4. **Clean up.** `/snmp/set trap-target="" trap-version=1`.

**Source.** [transcript][u-trap]; [listener and decoder][u-trap-sh].

## Syslog

1. **Linux.** A UDP listener; above 1024 any user can bind.

   ```sh
   socat -u UDP-RECV:5514 OPEN:syslog.txt,creat,append
   ```

2. **RouterOS.** The action name takes letters and digits only (7.25.3
   refused one with a hyphen).

   ```routeros
   /system/logging/action/add name=remote1 target=remote remote=<linux-ip> remote-port=5514
   /system/logging/add topics=info action=remote1
   /log/info "syslog-test-1"
   ```

3. **Verify.** `syslog.txt` holds `script,info syslog-test-1`.
4. **Clean up.** Remove the logging rule, then the action.

**Gotcha.** RouterOS ends a message with no newline, so datagrams appended
to one file run together. A receiver that splits on newlines needs to split
on datagrams instead.

**Source.** [transcript][u-syslog]; [setup][u-setup] (lines 85–88).

## NetFlow v9

1. **Linux.**

   ```sh
   mkdir nf && nfcapd -w nf -p 9995 -t 60
   ```

2. **RouterOS.** `/ip/traffic-flow/target` takes no `comment` (7.25.3).

   ```routeros
   /ip/traffic-flow/set enabled=yes interfaces=<router-if> active-flow-timeout=10s inactive-flow-timeout=10s
   /ip/traffic-flow/target/add dst-address=<linux-ip> port=9995 version=9
   ```

3. **Verify.** Generate traffic through `<router-if>`, wait for the flow
   timeout, stop `nfcapd` (`SIGTERM` flushes the file), then
   `nfdump -R nf`. The run listed flows of every protocol on the link,
   with a summary line.
4. **Clean up.** Remove the target; restore `/ip/traffic-flow` (default
   `enabled=no interfaces=all active-flow-timeout=30m inactive-flow-timeout=15s`).

**Source.** [transcript][u-netflow]; [setup][u-setup] (lines 89–92).

## MQTT

**Needs.** The router's `iot` package. A broker on Linux: the run used
`amqtt` (`uvx --from amqtt amqtt`, listening on 1883). Mosquitto's broker
wasn't run.

1. **Linux.** Start the broker and a subscriber:

   ```sh
   uvx --from amqtt amqtt &
   mosquitto_sub -h 127.0.0.1 -t 'test/#' -v
   ```

2. **RouterOS.**

   ```routeros
   /iot/mqtt/brokers/add name=b1 address=<linux-ip> port=1883 client-id=<router-name>
   /iot/mqtt/connect broker=b1
   /iot/mqtt/publish broker=b1 topic=test/up message=hello-from-router
   /iot/mqtt/subscribe broker=b1 topic=test/down
   ```

3. **Verify.** `mosquitto_sub` prints `test/up hello-from-router`. Then
   `mosquitto_pub -h 127.0.0.1 -t test/down -m hello-from-linux`, and
   `/iot/mqtt/subscriptions/recv/print` on the router shows it.
4. **Clean up.** `/iot/mqtt/disconnect broker=b1`, then
   `/iot/mqtt/brokers/remove b1`. Removing a connected broker fails
   (`Broker is connected`). The `recv` list keeps old messages until
   `/iot/mqtt/subscriptions/recv/clear`.

**Source.** [transcript][u-mqtt], [what the subscriber got][u-mqtt-sub];
[broker and subscriber][u-mqtt-sh]; [teardown notes][ux-mqtt].

## Not run

IPFIX (`version=ipfix`), SNMPv3, syslog over TCP or TLS, MQTT over TLS, and
`snmptrapd` as the trap receiver.

[u]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-u.txt
[u-setup]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-u.txt#L76-L112
[u-snmp]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-u.txt#L136-L148
[u-snmp-sh]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/tier-u-ctr.sh#L170-L175
[u-trap]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-u.txt#L281-L298
[u-trap-sh]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/tier-u-ctr.sh#L257-L283
[u-syslog]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-u.txt#L313-L317
[u-netflow]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-u.txt#L319-L334
[u-mqtt]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-u.txt#L260-L273
[u-mqtt-sub]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-u.txt#L358-L360
[u-mqtt-sh]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/tier-u-ctr.sh#L159-L169
[ux-mqtt]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-u-exploratory.txt#L205-L223
