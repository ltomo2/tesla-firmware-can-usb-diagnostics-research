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

## Host firewall and gateway notification

The daemon receives requests through a local Unix socket. The inspected `sbin/seceth` source includes separate host firewall states and sends a state notification toward the gateway when requesting a lock-state change. On the fused-device unlock branch it evaluates conditions before changing its state; the implementation also contains a timed grace period. `sbin/firewall` installs the corresponding input-chain rules.

These observations concern the **MCU host's requested firewall policy and gateway notification**. They do not show what a gateway switch does with the notification, that all diagnostic services are reachable, or that the request has been received or accepted on a particular vehicle. The Qt-related timing path has a timer-variable mismatch in the inspected script, so its intended delay must not be asserted as proven runtime behavior.

## GUI value is a decision input, not a proven requester

In `usr/tesla/UI/lib/libQtCarGUI.so.1.0.0`, `AccessPopup::accessCodeEntered()` conditionally writes `GUI_secethUIUnlockRequest` true. The relevant relocation is at `0x3dd5258` and the write path is around `0x2d2313e`–`0x2d23150`. A separate `CenterDisplay::restoreCustomerMode(QString const&)` path at `0x1c6ce78` writes the value false. The exact meaning of all checks surrounding the first write remains untraced.

The script consults that GUI value within one branch **while evaluating an already received request**. The value write does not itself demonstrate a call to the helper, a write to its socket, or a change to Ethernet state. Nor does the customer-mode reset prove a corresponding lock request.

## Gateway message reaches a checked vehicle-state value

In `usr/tesla/UI/lib/libQtCarVAPI.so.1.0.0`, `ModelSVehicleLink::initialize()` registers the `ModelS_DI_torque2_Message` handler through `UdpVehicleLink`. The reference binary's Ethernet gateway-message dispatch locates registered handlers. The identified handler's `processMessage` at `0x91e0f0` conditionally updates `VAPI_shiftState`; the update call is at `0x91e149` and its data-value relocation is `0x9c79d0`.

The image's `usr/local/bin/car-is-parked` reads `VAPI_shiftState` through `lv`, and `sbin/seceth` consults that helper in one branch when evaluating a request. This supports a chain from a **gateway-message receiver to a vehicle-state value used in a decision**. It does not identify the physical source bus, establish CAN gateway forwarding or prove that anyone can cause a separate request. A value used as a condition and a request sent to the socket are different steps.

## Remaining questions

1. Which real clients can reach and successfully use the ODIN WebSocket handler under the applicable configuration and authentication policy?
2. Are there other helper or socket requesters, including indirect or dynamically constructed callers?
3. What are the physical source, gateway routing and permissions for the message that reaches the MCU's gateway-message handler?
4. What does the receiving gateway do with the requested state notification, and what additional switch, firewall and service controls apply?
5. Does a particular Loki version use any of these paths, and do the Model 3/Y `VCLEFT_OTAState` or `VCLEFT_obdEthernetActive` signals change during its workflow?

Loki's [2.7.0 announcement](https://lokidiagnostics.com/loki-2-7-0/) claims a CAN-based Ethernet unlock with displays on for tested Model 3/Y configurations; it does not identify the internal mechanism. The later [Loki Pro manual](https://lokidiagnostics.com.cn/wp-content/uploads/2026/08/LOKI-Pro-Tesla-Package-1.0.9-EN-ZC-Technology.pdf#page=10) illustrates a different-looking MCU3 recovery/sleep workflow. Neither source demonstrates a connection to this MCU2 code. A matching producer implementation or time-aligned, version-matched passive recording is needed to test those links.
