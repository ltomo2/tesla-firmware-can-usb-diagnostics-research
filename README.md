# Tesla Firmware, CAN, USB and Diagnostic Recovery Research

An independent research notebook about Tesla vehicle computers, CAN messages, infotainment USB handling, diagnostics, recovery and aftermarket tooling. It tracks **what a specific artifact shows**, the claims that remain hypotheses, and the evidence needed to distinguish them.

Detailed notes: [claims and evidence](docs/claims-and-evidence.md) · [USB and firmware](docs/usb-and-firmware.md) · [seceth, ODIN and CAN trace](docs/seceth-can-trace.md) · [diagnostics and updater](docs/diagnostics-and-updater.md) · [navigation and autonomy](docs/navigation-and-autonomy.md) · [research inventory](docs/research-inventory.md) · [other investigations](docs/other-investigations.md).

Retained third-party reference: [historical Tesla Toolbox client evidence](evidence/toolbox-client/README.md), a separate client-side artifact whose version relationship to the MCU2 image remains unverified.

Research data: [2026 Linux CVE announcement screening CSVs](evidence/linux-cve-2026/README.md), including the Linux 5.4 candidate list and parsing failures. These are screening results, not confirmed Tesla vulnerabilities.

**Current status:** the relationship between VCLEFT silence, MCU recovery, diagnostic Ethernet and the aftermarket products OdinMode and CoilShift is not established. Signal names, product marketing and static firmware traces are leads, not proof of a complete operating sequence or a security vulnerability.

## Research index

| Area | What has been examined | Current boundary |
| --- | --- | --- |
| [VCLEFT, update state and diagnostic Ethernet](#vcleft-update-state-and-diagnostic-ethernet) | Community CAN and diagnostic definitions; public Loki material | Signal triggers, recovery relationship and port equivalence remain unknown. |
| [MCU2 USB and diagnostics](#mcu2-usb-and-diagnostics) | Offline static review of an Intel MCU2 firmware image | A normal update path was traced; no aftermarket initial-access mechanism was identified. |
| [Isolated x86-64 USB lab](docs/usb-and-firmware.md#isolated-x86-64-usb-lab) | Original-kernel virtual boot and separate instrumented source-drift builds | Virtual USB reached selected Tesla userspace consumers; no successful mount, exploit or product attribution was demonstrated. |
| [OdinMode and CoilShift](#odinmode-and-coilshift) | Public vendor descriptions, CoilShift extension sources and MCU2 USB consumers | No authentic OdinMode USB descriptors, product-to-service trace or CoilShift bootstrap implementation was available. |
| [X170 and X179 CAN paths](docs/usb-and-firmware.md#tracing-the-can-paths-in-model-y-sop5-and-sop6) | Tesla SOP5/SOP6 wiring, Loki material and controller teardown references | SOP6 RHD shows a direct VCLEFT splice; VCRIGHT's internal topology and filtering remain unverified. |
| [Gateway and CAN diagnostics](#gateway-and-can-diagnostics) | Static review of one Model Y gateway reference; community signal catalogs | Findings are image-specific and do not establish a general diagnostic command path. |
| [Autopilot, maps and user interface](#autopilot-maps-and-user-interface) | Comparative ICE GUI and publicly available APE/CAN research | Earlier hardware and separate observations do not establish current HW4 acceptance or rejection logic. |

The terms **MCU2 / Intel**, **MCU3 / AMD**, gateway, HW2.5, HW3 and HW4 identify different artifacts or systems. Similar version strings, names or screenshots do not prove equivalent behavior across them.

## VCLEFT, update state and diagnostic Ethernet

The working hypothesis is that a software update or reinstall might be associated with MCU recovery, a change in VCLEFT communication, and availability of diagnostic Ethernet. Each link needs independent evidence; the hypothesis does not establish causation or reduced permissions.

The [LOKI Pro Tesla manual](https://lokidiagnostics.com.cn/wp-content/uploads/2026/08/LOKI-Pro-Tesla-Package-1.0.9-EN-ZC-Technology.pdf#page=10) shows an MCU3 example whose displayed sequence includes putting VCLEFT in silent mode, sending the MCU to recovery or sleep, waiting up to five minutes and unlocking Ethernet. It does not disclose the underlying commands or establish that a normal software reinstall causes the sequence.

Separately, a [LOKI 2.7.0 announcement](https://lokidiagnostics.com/loki-2-7-0/) claims a CAN-based Model 3/Y diagnostic Ethernet unlock with displays on. This is a **vendor capability claim**, not an independently observed trace. The announcement and the later manual may describe different versions or workflows; an illuminated display does not rule out a background recovery state.

The community [Tesla CAN signal database](https://github.com/talas9/tesla-can-signal-db) defines a multiplexed `VCLEFT_status` message in its Model 3/Y 2026.26.6.5 Vehicle CAN data. Its fields include:

| Field | Evidence from the catalog | What it does not establish |
| --- | --- | --- |
| `VCLEFT_OTAState` | One-bit field on status page 0 | Which update, component, transition or recovery state changes it; a value legend is not provided. |
| `VCLEFT_obdEthernetActive` | One-bit field on status page 0 | Which Ethernet interface it describes, when it changes, or whether diagnostic services are authorised. |
| `VCLEFT_obdDeviceDetected` | One-bit field on status page 1, described by the catalog as detection of an external OBD-port device | Its precise detection method or equivalence to Loki's MCU Ethernet connection. |

The database marks layouts as validated when supported by its specified methods; that is not a claim that physical semantics or causality have been established. Its README explains why a **plausible** recorded-log verdict can coexist with a **validated** generated layout. The related `VCSEC_recoveryModeRequested` name is another lead, not proof of an MCU recovery command.

Tesla's [Model 3/Y diagnostic-interface bulletin](https://service.tesla.com/docs/ServiceBulletins/External/CD/CD-20-17-001_Model_3Y_Third-Party_CAN_Bus_Interface_R4.pdf) distinguishes configurations with a separate diagnostic connection from an OBD ancillary port. Connector topology and protocol must be matched to the actual vehicle and build; the field name alone does not identify Loki's physical route.

### CAN termination is a different lead

The [2026.26.6.5 ODJ definitions](https://github.com/talas9/tesla_odj/tree/main/firmware/2026.26.6.5) name `VEHICLE_CAN_TERMINATE` and `VEHICLE_CAN_UNTERMINATE`. A [VCLEFT alert description](https://stats.tessie.com/alerts/VCLEFT_a197_VEHCANUndertrminate) associates the former with adjustable CAN termination being off when expected on. This supports **electrical bus termination** as the interpretation, rather than a direct instruction for VCLEFT to stop transmitting. No evidence examined links either routine to Loki's silent-mode step.

## MCU2 USB and diagnostics

Offline static analysis examined Intel MCU2 `2026.26.6.1`, image SHA-256 `26a3050de74a13490b038cbce1d89d459aa231c46195c8eca883131c8bc28600`. The image itself and its contents are not distributed here. The static work did not contact a vehicle; a separate isolated [virtual-machine experiment](docs/usb-and-firmware.md#isolated-x86-64-usb-lab) executed components from the examined image.

- The traced USB mount notification updates firmware availability and UI state. A recovered UI path issues a separate start request from an **Install USB Software Update** button; this is not proof that no indirect or alternative caller exists.
- The configured `create_usb_job` route passes through a local proxy to Tesla's firmware API. The remote backend's acceptance policy and any product-specific transaction remain unobserved.
- The inspected updater's primary-firmware path has a signature gate; under its fused-device policy it requires the production-key path. This finding does not cover every secondary, legacy, recovery or update pathway.
- USB media handling, filesystem/mount handling, update-media serving and a USB microphone consumer are present in the investigated image. Their existence does not prove a vulnerability or connect a particular aftermarket device to one of those services.

The image's kernel was identified as `5.4.302-PLK`. A version string alone does not establish whether any particular upstream fix was backported. The microphone consumer's real device responses, effective runtime privilege and parser behavior require further evidence.

In a separate offline QEMU experiment using the original kernel and firmware root, an emulated read-only USB storage device became a block disk, and tracing recorded reads by `udevd`, Tesla `mounterd` and a filesystem-check child. This establishes a virtual guest's userspace access to that disk; a successful mount, application launch, vulnerability, aftermarket-product mechanism or physical-vehicle behavior was not demonstrated. [Lab details](docs/usb-and-firmware.md#isolated-x86-64-usb-lab)

## OdinMode and CoilShift

[OdinMode](https://odinmode.com/) describes an aftermarket USB product; its product description alone does not reveal the USB class, descriptors, protocol or Tesla-side receiving service. Tesla's own diagnostic software also uses the name ODIN; the naming overlap is not evidence that the accessory invokes Tesla ODIN tasks.

[CoilShift's public extension repository](https://github.com/ivan-prodanov/coilshift-repo) describes an unofficial software-extension ecosystem and exposes package-side SDK material. The core engine and the initial privilege-acquisition and startup chain were not established from the reviewed public sources. A USB artwork path in stock MCU2 was traced to ordinary media handling, not to an identified privileged bootstrap.

Neither a shared connector nor a similar marketing feature establishes that OdinMode and CoilShift share an implementation. Authentic device descriptors, product-specific traffic or an independently attributable implementation would be needed to identify a route.

## Gateway and CAN diagnostics

A static analysis of one `2026.26.6.5` Model Y reference gateway image (`gtw3/141/gwapp.img`, SHA-256 `366bb1fabeba39138ae014587ff5c47ccc12d1cd58a9f5874817b993afe7f5e4`) did not establish a CAN arbitration ID feeding the examined UDP diagnostic handler set. A historically suggested ID did not resolve to a descriptor-selected command callback in that image. This is a bounded static finding: it does not show the frame is ignored by every common path or establish behavior on another gateway or vehicle.

The [signal database](https://github.com/talas9/tesla-can-signal-db) differentiates Ethernet-side IDs from CAN IDs and notes an inferred Party-bus mapping. A signal description is not recorded traffic. Correct vehicle, firmware, bus, capture duration, drop counters, multiplexing and event timing matter when interpreting silence or missing messages.

## Autopilot, maps and user interface

The independent [Tesla APE research project](https://github.com/talas9/tesla-ape-research) examines FSD and traffic-light-control eligibility, GUI paths and separate CAN observations. Its documentation distinguishes an ICE touchscreen artifact, older APE artifacts and live HW4 observations; it says matching current AMD touchscreen and HW4 executables were unavailable. Its warning-aligned observations do not establish the current HW4 rejection predicate or a Loki recovery event.

The reported map-support check, region-related checks and managed feature inputs are separate concepts. A screenshot, unavailable-reason field or a successful message transmission does not by itself prove a specific backend decision, accepted control state or behavior in motion.

The separate [Tesla Docker UI research project](https://github.com/talas9/tesla-docker-public) documents a way to render a user-supplied QtCar interface in a host environment. It is useful for UI study when compatible; it does not simulate a whole car, demonstrate live gateway behavior, or establish a recovery-state access path.

## Evidence standards and open questions

We distinguish **static artifact findings**, **measured observations**, **third-party or vendor claims**, and **hypotheses**. Where possible, observations should have a dated artifact, firmware and hardware identifier, integrity hash, exact source location, and a statement of measurement limits. A missing frame is not proof of silence if the bus, capture coverage or event timing are uncertain.

The main missing evidence is:

1. A version-matched VCLEFT producer implementation or documented semantics for the OTA and Ethernet fields.
2. A time-aligned record of a known Loki workflow, with CAN and MCU state evidence sufficient to distinguish silence, sleep, recovery and update activity.
3. Evidence identifying the diagnostic Ethernet connection and its access state for the relevant vehicle and build.
4. Authentic OdinMode or CoilShift implementation or communication evidence connecting a product to a specific Tesla-side component.

Public links identify external sources; they should be evaluated for provenance and update date. This notebook is not affiliated with Tesla or the aftermarket vendors, and does not claim a proven vulnerability from the evidence above.
