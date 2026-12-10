# MCU2 diagnostic Ethernet: ODIN caller and gateway-message evidence

An offline static investigation of an **Intel MCU2 2026.26.6.1** firmware image identifies an ODIN plugin that can request a `seceth` unlock and identifies separate inputs that `seceth` may consult. The evidence does **not** establish a physical-CAN-to-unlock path, prove that Loki uses this code, or show successful access on a vehicle.

This analysis did not execute the target firmware or communicate with a vehicle. Firmware bytes, private captures and identifiers are not included. Paths below identify members **inside the firmware image**. Binary addresses are x86-64 ELF link-time addresses; they are not live addresses. The results should not be generalized to MCU3/Ryzen or a different version without equivalent evidence.

## Artifact identity

| Image member | SHA-256 |
| --- | --- |
| `opt/odin/odin` | `662d5c9643f323a12aeb47d5239683ebb9eed93e29cd065c9e2d200b415da3ed` |
| embedded `odin.core.engine.plugins.seceth` module | `3b1813dbc70b2038ae4025b3e3965fe99355dd4b8dbe29e2ed5df95601d4b41e` |
| `sbin/seceth` | `74d95e50f157e74d21ade95bd989e28710c509713c446f851664b18764871524` |
| `usr/tesla/UI/lib/libQtCarGUI.so.1.0.0` | `8188ea8f6f2b580cb10ecae1848531269f23bddabf6f3f66a59983f24edc6644` |
| `usr/tesla/UI/lib/libQtCarVAPI.so.1.0.0` | `7cd3d66ed051afe82b15d16d5f66855d25869dfacf869d4631f591599114a75a` |

## Identified ODIN requester

The image's Model S and Model X `opt/odin/data/ModelS/interfaces.yaml` and `opt/odin/data/ModelX/interfaces.yaml` both list the `seceth` plugin. The ODIN launcher is in `etc/sv/odin-engine/run`; `etc/sv/seceth/run` separately starts the `seceth` daemon.

Static recovery of the embedded Python 3.10 plugin shows the following application-level flow:

```text
ODIN WebSocket handler
    -> calls token-validation function
    -> increments an authenticated reference
    -> starts periodic unlock-maintenance work
    -> non-Tegra branch invokes the local seceth helper
    -> seceth daemon evaluates its own request conditions
```

The bytecode names `count_authenticated_reference`, `check_token`, `validate_and_decode_message`, `SecethPingSingleton.periodic_ping` and `SecethPingSingleton.run_ping`. The non-Tegra helper reference is `/sbin/seceth`; the image's ODIN AppArmor abstraction also permits execution of that helper. These facts establish an **installed static requester path**, not that an off-host client can reach it or cause a successful unlock. The active server binding, actual route registration and reachable transport were not independently observed. The validator contains fuse-state-dependent paths; this is not evidence that all devices enforce identical checks or that a suitable token can be obtained.

## ODIN CAN-over-Ethernet receive path

The same ODIN archive contains a separate CAN-facing receive and monitoring path. Its `odin.platforms.gen2.gateway.Gen2Gateway.open_connections` code configures `CanEthProtocol` with a queue callback. `odin.platforms.gen2.protocols.caneth.CanEthProtocol.datagram_received` parses bus, message identifier, length and payload from a received gateway datagram and passes the record to that callback. `Gen2Gateway._put_message` queues data only for message keys present in its subscriber mapping; a full queue has its oldest entry removed. That last observation is limited to this queue method, not all vehicle traffic or every input path.

The `odin.core.engine.plugins.signals.monitor_signals` function separately reads selected signal values and broadcasts `SignalsChanged` notifications. The inspected function contains no direct call to the seceth plugin. A CAN message monitor also invokes registered callbacks generically; this is an explicit unresolved indirect-call boundary, not proof that any particular callback requests an unlock.

For a bounded cross-module check, all 1,685 entries in the installed ODIN archive's Python module table were decompressed and their code-object names and string constants recursively scanned for `seceth`, the unlock endpoint and the plugin's authenticated-reference functions. Only the seceth plugin contained these references. No error occurred decoding those entries. This is **not an exhaustive whole-system call graph**: dynamically constructed or encoded references, generic callbacks, native code, external clients and other firmware versions remain outside that conclusion. No connection from the CAN-over-Ethernet receiver to initiation of the ODIN seceth request was recovered.

The decompressed Python marshal records for `odin.platforms.gen2.gateway`, `odin.platforms.gen2.protocols.caneth`, and `odin.core.engine.plugins.signals` have SHA-256 `6e13dd796c39549b8900fec9e1f04bf95e5260bfcec1979d7fde376699c953b4`, `8133418348f7e3671b5b18ce32768337ee426bce7ed3b1f5d0e44f979b2b7747`, and `be15b114df4723d14e778d841551eec10fb37b875b5279767b87067ea8b205b4`, respectively. These are records from the image identified above, not independently executed services.

## Separately captured Toolbox client

An independently retained, historical Tesla Toolbox web asset contains a client-side action labelled `KEEP_THE_HOPE_ALIVE`. Its middleware uses a configured local ODIN WebSocket endpoint, selects a token payload from client state and sends that payload when the connection opens. Local-connection and firmware-update UI branches can dispatch the same action. The examined state is named `tegraUnlock`; it is not evidence that this branch is used on the Intel MCU2 image above. See the [Toolbox client evidence and source provenance](../evidence/toolbox-client/README.md) for the retained asset and its digest.

This is a static potential **WebSocket client**, not an observed session. The retained client and firmware server come from different acquisition contexts and have not been shown to form a version-matched live pair. The code does not show that a CAN message initiates the action, that Loki uses it, that a valid token was available, or that an unlock occurred. The vehicle-side helper and policy checks remain separate from the client's request.

## Host firewall and gateway notification

The daemon receives requests through a local Unix socket. The inspected `sbin/seceth` source includes separate host firewall states and sends a state notification toward the gateway when requesting a lock-state change. On the fused-device unlock branch it evaluates conditions before changing its state; the implementation also contains a timed grace period. `sbin/firewall` installs the corresponding input-chain rules.

These observations concern the **MCU host's requested firewall policy and gateway notification**. They do not show what a gateway switch does with the notification, that all diagnostic services are reachable, or that the request has been received or accepted on a particular vehicle. The Qt-related timing path has a timer-variable mismatch in the inspected script, so its intended delay must not be asserted as proven runtime behavior.

## GUI value is a decision input, not a proven requester

In `usr/tesla/UI/lib/libQtCarGUI.so.1.0.0`, `AccessPopup::accessCodeEntered()` conditionally writes `GUI_secethUIUnlockRequest` true. The relevant relocation is at `0x3dd5258` and the write path is around `0x2d2313e`–`0x2d23150`. A separate `CenterDisplay::restoreCustomerMode(QString const&)` path at `0x1c6ce78` writes the value false. The exact meaning of all checks surrounding the first write remains untraced.

The script consults that GUI value within one branch **while evaluating an already received request**. The value write does not itself demonstrate a call to the helper, a write to its socket, or a change to Ethernet state. Nor does the customer-mode reset prove a corresponding lock request.

## Gateway message reaches a checked vehicle-state value

In `usr/tesla/UI/lib/libQtCarVAPI.so.1.0.0`, `ModelSVehicleLink::initialize()` registers the `ModelS_DI_torque2_Message` handler through `UdpVehicleLink`. The reference binary's Ethernet gateway-message dispatch locates registered handlers. The identified handler's `processMessage` at `0x91e0f0` conditionally updates `VAPI_shiftState`; the update call is at `0x91e149` and its data-value relocation is `0x9c79d0`.

**Handler attribution correction:** the nearby initialization using identifier `0x20e` resolves to the `ModelS_Sunroof_Message` vtable, not the `ModelS_DI_torque2_Message` vtable. The torque2 handler is the next registration, using Ethernet-side identifier `4`. These are static handler identifiers, not proof of a physical CAN route. A proposed association of `0x20e` with torque2 is unsupported by this binary.

The image's `usr/local/bin/car-is-parked` reads `VAPI_shiftState` through `lv`, and `sbin/seceth` consults that helper in one branch when evaluating a request. This supports a chain from a **gateway-message receiver to a vehicle-state value used in a decision**. It does not identify the physical source bus, establish CAN gateway forwarding or prove that anyone can cause a separate request. A value used as a condition and a request sent to the socket are different steps.

## Cross-bus descriptor comparison

The same MCU2 image's `usr/tesla/UI/lib/libQtCarCANData.so.1.0.0` (SHA-256 `40532a62d79910508a8b9c5200285423f357153f2cb034d86b1ec0cca6b3b67f`) contains distinct `PT_messages`, `CH_messages` and `ETH_messages` tables. Static inspection found a `DI_torque2` entry in each table, each with a signal named `DI_gear`. The first numeric fields in those entries are 278 for PT, 280 for CH and 4 for ETH. The ETH-side value 4 matches the registered MCU gateway-message handler above. The same image's `usr/tesla/UI/assets/diagCAN-config.json` independently lists those bus names and `DI_torque2`, but does not itself map that message to a particular bus.

This strengthens the evidence that the MCU's `VAPI_shiftState` decision input corresponds to a gear-related signal with named definitions for several buses. It does **not** prove a physical CAN frame reaches that MCU handler, determine gateway routing or authentication, establish what would happen on an actual car, or show that the signal initiates the separate ODIN request. Numeric Ethernet-side and CAN-side identifiers must not be treated as interchangeable.

In a bounded check of an existing recording, frames with one candidate CAN-side identifier had eight-byte payloads, whereas the examined MCU2 message definition specifies six bytes. That numeric match cannot identify those frames as the candidate message. Capture bus, vehicle firmware and event context were also not established; the recording therefore does not demonstrate this route or an unlock.

## Remaining questions

1. Which real clients can reach and successfully use the ODIN WebSocket handler under the applicable configuration and authentication policy?
2. Are there other helper or socket requesters, including indirect or dynamically constructed callers?
3. What are the physical source, gateway routing and permissions for the message that reaches the MCU's gateway-message handler?
4. What does the receiving gateway do with the requested state notification, and what additional switch, firewall and service controls apply?
5. Does a particular Loki version use any of these paths, and do the Model 3/Y `VCLEFT_OTAState` or `VCLEFT_obdEthernetActive` signals change during its workflow?

Loki's [2.7.0 announcement](https://lokidiagnostics.com/loki-2-7-0/) claims a CAN-based Ethernet unlock with displays on for tested Model 3/Y configurations; it does not identify the internal mechanism. The later [Loki Pro manual](https://lokidiagnostics.com.cn/wp-content/uploads/2026/08/LOKI-Pro-Tesla-Package-1.0.9-EN-ZC-Technology.pdf#page=10) illustrates a different-looking MCU3 recovery/sleep workflow. Neither source demonstrates a connection to this MCU2 code. A matching producer implementation or time-aligned, version-matched passive recording is needed to test those links.
