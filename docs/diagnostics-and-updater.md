# Gateway diagnostics, update verification and Autopilot control research

This note summarises separate **static-analysis** investigations. The artifacts are reference builds, not a declaration of what runs on any particular vehicle. No firmware, diagnostic command or network request was executed as part of the analyses described here.

## Evidence boundaries

| Artifact | Identity | Use and limitation |
| --- | --- | --- |
| Intel MCU2 updater | `deploy/gadget-updater` from MCU2 `2026.26.6.1`, SHA-256 `b9d89dffd90088b91a763b7c90bb5dc2a7fd231bb23b9badc7138869bfd679ce` | Recovered Go symbols, types and instruction paths. This does not establish behavior of a different AMD/MCU3 build. |
| Model Y gateway reference | `gtw3/141/gwapp.img`, 2026.26.6.5 reference, SHA-256 `366bb1fabeba39138ae014587ff5c47ccc12d1cd58a9f5874817b993afe7f5e4` | PowerPC VLE gateway analysis. It is a separate image from the MCU2 client; a name in the client is not automatically a gateway symbol. |
| MCU diagnostic helper | `usr/sbin/gw-diag` from the MCU2 `2026.26.6.1` image | Supplies client-side names for comparison. Names alone do not prove corresponding gateway handler behavior. |
| Autopilot reference | Retained HW3 AP binaries identified as `2024.27.25` | Read-only expression and data-flow analysis, not verification of HW4 or of an installed vehicle. |

The firmware bytes and disassembly are not distributed here. Source-level statements below refer to observed binary symbols or implementation paths in the identified artifacts. A checked artifact hash or instruction match establishes correspondence to the reference bytes, not runtime reachability, authorization or success.

## Updater commands and session state

The Intel `gadget-updater` contains an HTTP command server and session-handshake handling. Analysis of the recovered private-command handler found checks on the request's peer address and an internal authorization-related context field for the action paths examined. The internal field was not identified as a particular external credential, and inspecting a handler does not establish whether an outside request can reach it or pass all other checks.

The same binary registers several staging, download and update operations. Registration, a recognizable name, or a permissive-looking branch does not mean a request is accepted on a particular vehicle: session state, peer, authorization, validation and downstream policy all matter. A fuse-related restriction was observed for one handshake endpoint; it must not be assumed to apply identically to every handler or to exhaust the platform's safeguards.

The generic private-task machinery saves status through `Session.SaveSessionToDisk`, and restoration code can read saved session state. A persisted status is **not** proof an operation repeats after reboot. For the handshake handlers examined, a direct save from that operation alone was not established; another session save could behave differently. Static code paths do not prove a successful durable write or physical reboot behavior.

Useful symbols in the identified updater include `RunHTTPCommandServer`, `privateCommandHandler`, `RegisterPrivateCommand`, `Session.SaveSessionToDisk`, and `Session.RestoreSessionFromDisk`. These names are navigation anchors, not instructions to access the service.

## Update package selection and integrity

The MCU2 updater analysis recovered distinct flows for primary firmware and secondary components. Package source and session information are inputs to a staged workflow; a URL or handshake value is not itself a replacement for the trust keys.

For the inspected primary-firmware path, `validateOfflineFirmwarePackage` leads to `bank.ValidateNaclSignature`. The fused-device verification policy selects the production-key path. These are binary findings in the identified reference, not proof that any particular vehicle completed an update.

Different descriptors have different verification behavior. Some AP-related local cache descriptors set flags that skip local signature verification and use hash-based local checks. Those caches have a different intended consumer from the MCU primary root filesystem; the inspected code does not establish the remote component's verification policy. It would be incorrect to describe this observation either as a universal signature bypass or as proof that every update artifact is verified identically.

An Intel kernel redeployment helper was also traced performing a copy and comparing the source and destination. That comparison is a file-equality check; it is not by itself a public-key signature check. The enclosing package validation and boot-chain acceptance remain separate questions.

## Gateway message dispatch and CAN ingress

### MCU2: ODIN requester and inputs to `seceth`

In the inspected Intel MCU2 2026.26.6.1 image, the installed `/opt/odin/odin` PyInstaller archive contains `odin.core.engine.plugins.seceth`. A static bytecode trace identifies an application WebSocket handler that calls token validation before increasing its authenticated reference count. A background maintenance path invokes the local `seceth` helper on its non-Tegra branch. The image's Model S and Model X `opt/odin/data/.../interfaces.yaml` configurations list this plugin. The module SHA-256 is `3b1813dbc70b2038ae4025b3e3965fe99355dd4b8dbe29e2ed5df95601d4b41e`; the containing executable SHA-256 is `662d5c9643f323a12aeb47d5239683ebb9eed93e29cd065c9e2d200b415da3ed`.

This identifies a configured static caller. It does not establish active WebSocket binding, runtime reachability, token issuance, uniform validation across fuse states, acceptance by the local daemon, gateway switch behavior, or use by Loki. The helper relays a request to the daemon; the daemon evaluates its own conditions, updates MCU firewall policy and notifies the gateway. Neither an application socket nor a gateway notification alone proves traffic reached a specific service.

The GUI and vehicle-state traces identify **decision inputs**, not independent requesters. In the same image `libQtCarGUI.so.1.0.0` (SHA-256 `8188ea8f6f2b580cb10ecae1848531269f23bddabf6f3f66a59983f24edc6644`) contains a conditional `AccessPopup::accessCodeEntered()` write to `GUI_secethUIUnlockRequest`; `sbin/seceth` checks that data value in one branch while evaluating a request. The exact GUI conditions and any direct GUI-to-socket call are unresolved.

Separately `libQtCarVAPI.so.1.0.0` (SHA-256 `7cd3d66ed051afe82b15d16d5f66855d25869dfacf869d4631f591599114a75a`) registers a `ModelS_DI_torque2_Message` handler. A gateway-message processing path dispatches to this handler, which can set `VAPI_shiftState`; the local parked-state helper reads that value for a `seceth` condition. The actual physical bus source and gateway forwarding route were not proven. An input influencing a check does not by itself create the separate request, demonstrate that a CAN frame can unlock Ethernet, or identify Loki's mechanism.

### Separate Model Y gateway reference

The Model Y reference gateway contains a network message dispatcher and table of handler references. Some entries were correlated with names present in the **separately built MCU diagnostic helper**. Several such names sound like reboot, sleep, shell or power actions, but the bounded gateway instruction sequences did not establish that the names accurately describe live effects. In particular, the reviewed spans did not prove a usable shell, a sleep-delay control, physical power switching, or a complete recovery sequence.

Some entries have handler pointers while others are null. A populated table entry does not prove that an arbitrary input passes the dispatcher, policy, state and other checks. The relationship between gateway code, physical vehicle state, network reachability and effective permissions remains unresolved for the actual target vehicle.

The companion CAN-ingress review found **no established CAN identifier feeding the examined network diagnostic handler set** in this reference image. One historical candidate had an ordinary receive descriptor on the Vehicle bus but no descriptor-selected receive callback; the other reviewed bus mappings did not identify it as that command path. That is a bounded observation, not proof that the frame is globally ignored or that no indirect path could exist.

The retained gateway-reference archive contains four distinct `gtw3` image variants associated with the separately sourced 2026.26.6.5 reference. The `141` variant is the Model Y-associated image described above; none has been verified as the gateway paired with the examined legacy Intel MCU2 2026.26.6.1 image. A bounded local filename and archive inventory did not identify a confirmed matching legacy gateway image; it does not rule out embedded or undiscovered artifacts. In particular, the Model Y CAN study examined a different network-dispatch table, not the gateway notification used by the MCU2 `seceth` script. Its negative result therefore does not establish whether physical CAN can indirectly affect `seceth` on MCU2.

## Autopilot configuration and CAN reachability

Separately, the retained HW3 `2024.27.25` Autopilot reference contains a group identified as `HttpDevControl`. The reviewed CAN receiver consumes data from that group, and a different bridge/replication path has a group writer. The analysis did **not** recover a CAN-accessible setter for the specific field examined.

The distinction is important: reading a configuration group on a CAN-processing path does not prove incoming CAN can write it. The recovered logical expressions also had multiple independent conditions; changing one candidate field alone would not establish the desired planner or perception behavior. Neither a CAN-only switch nor a validated runtime visual or driving effect was demonstrated.

See the [APE research project](https://github.com/talas9/tesla-ape-research) for independently documented work on GUI eligibility, historical APE artifacts and separate HW4 observations. Its own notes caution that matching current AMD and HW4 executables were not available and that recorded transport or feedback does not itself establish ECU acceptance.

## What remains unproven

- That any updater or gateway path identified in these reference images can be reached or has the same effect on another build or a live vehicle.
- That a software reinstall causes the state described as MCU recovery in a particular aftermarket workflow.
- That CAN message silence, a named updater action, diagnostic Ethernet activity and access-control changes form one causal chain.
- That the examined paths demonstrate an exploit, an unsigned primary firmware installation, arbitrary code execution, or a product-specific initial-access mechanism.

Further evidence would need to identify exact hardware and software, distinguish client names from gateway implementation, and correlate timestamps and conditions with authenticated source or appropriate observations. In the absence of that evidence, conclusions remain scoped to the inspected bytes.
