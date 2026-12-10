# Research inventory and unresolved questions

This inventory summarises selected related work across diagnostics, firmware, navigation, user-interface behaviour and CAN. It is **not an exhaustive catalogue** and does not assert that separate experiments were performed on the same hardware or firmware. Some supporting disassembly, analysis and private captures are not published in this repository; findings described from them are research reports, not independently reproducible proofs. No proprietary firmware, personal captures or vehicle identifiers are included.

For the current recovery and USB hypotheses, see the [claims and evidence ledger](claims-and-evidence.md).

## Navigation country and feature eligibility

**Reference:** Intel MCU2 2026.26.6.1. Static traces identify a country lookup service used by `QtCarTMServer`: a successful lookup writes `NAV_vehicleCountryCode`, and a GUI-side path includes that value and its timestamp in a UDP/IP message directed toward components labelled “Turbos”. A separate map-edge path writes `INAV_vehicleCountry`. These are different variables and paths; the later follow-up corrected an earlier incomplete symbol inventory that had not found the latter.

**Boundary:** A transmitted value does not establish the receiver's interpretation or an Autopilot/FSD decision. Links between the different country variables and the current Ryzen/HW4 implementation were not established. An isolated reference-code experiment found that changing a configured country alone did not make the FSD eligibility check true when other inputs remained false. It does not establish a universal eligibility rule.

## Autopark and visualisation

**Static reference:** A 2026.26.6.5 GUI/VAPI analysis identified a general Autopark-related feature-configuration input and an outgoing capability signal. It did not establish a dedicated unlock for a specific smart-parking feature, receiver acceptance, or whether a button would appear in a real vehicle.

**Simulator observations:** Separate experiments used a 2024.27.25 HW3 reference producer and a 2026.26.6.5 Intel display receiver, with synthetic status inputs and no physical vehicle communication. In the incomplete simulator, a visualisation-related input changed its decoded shared-state Boolean; the tests did not provide a valid, populated driving scene and did not establish the effect on real driving visuals. A synthetic planner-status experiment changed an internal city-streets indicator but likewise did not establish enhanced visuals or planner behaviour. A renderer outcome in this mixed-version simulator must not be generalised to a car.

Related public research includes the [APE eligibility investigation](https://github.com/talas9/tesla-ape-research), which distinguishes recovered touchscreen paths from observed diagnostic values and says the matching current AMD/HW4 rejection predicate remains unknown.

## Gateway and diagnostic routing

**Reference:** A Model Y-associated 2026.26.6.5 gateway image, with separate MCU2 client references. Static analysis identified separate CAN receive dispatch and network-diagnostic dispatch paths. One historical candidate did not select a command callback in the inspected receive descriptor, and direct callback-pointer checks did not connect the recovered CAN mapping to the network handler table.

**Boundary:** This does not prove that no indirect path exists, that any service is reachable on a particular vehicle, or that a historical result applies to another build. The same reference analysis traced distinct sources for two identity buffers used in an authorisation-related path; it did not recover a vehicle's actual identities or establish access on a running system.

## USB consumers and `mounterd`

**Reference:** Intel MCU2 2026.26.6.1, offline static analysis. The image contains a supervised `mounterd` service with device-event monitoring, block metadata probing and filesystem-specific checks on selected paths. Other configured USB-related consumers include a microphone-control process, input handling and services that use files after a mount.

**Boundary and correction:** These static observations alone do not prove exploitability or effective live privileges. In a separate original-kernel virtual-machine experiment, later traces established a virtual USB-backed block disk and reads by `udevd`, Tesla `mounterd` and a filesystem-check child. An earlier version of this inventory incorrectly reported that the block disk and userspace reads were unestablished; that was true only of earlier runs. A successful mount, IPC destination, app launch and physical-vehicle behavior remain unproven. See the [lab summary](usb-and-firmware.md#isolated-x86-64-usb-lab).

## Firmware update and map verification

**Reference:** Intel MCU2 2026.26.6.1. Static updater analysis identifies state-dependent request handling and package-specific validation. A primary firmware signature verification path is present under the inspected policy. The exact USB-job-to-backend-to-installed-package chain and effective runtime state remain open. Some secondary/cache policy branches differ, so these results must not be applied indiscriminately to all downloads.

**Controlled map comparison:** A separate offline experiment using the ICE 2026.26.6.5 verifier found that an original older map package verified under the examined production key, while two single-byte modified copies failed the original signature check. This establishes the result only for the tested package, verifier and modifications; it does not establish every updater branch or the behaviour of newer Ryzen firmware.

## Captures, integrity and evidence boundaries

CAN captures and diagnostic snapshots can identify observed messages, timing and value changes in their recorded window. They cannot on their own establish an unobserved sender, an ECU's internal reason, the absence of frames lost before capture, or controller acceptance. A capture with missing receive-error or overflow detail cannot distinguish all causes of gaps. For generated signal databases, firmware, vehicle, bus, multiplexing and identifier mapping must be checked before comparing a capture.

Some experiments above included passive observations or simulated/host-side execution; the static firmware traces themselves do not prove corresponding live operation. For each new claim, distinguish static analysis, simulation, third-party documentation, actual recorded observation and hypothesis.
