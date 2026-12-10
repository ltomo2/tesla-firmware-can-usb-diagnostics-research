# Additional Tesla research and boundaries

This page indexes additional threads in the research collection. The analyses described below are not all from the same vehicle, software version or hardware generation. Where source artifacts or captures are not published, the results are reported findings rather than independently reproducible demonstrations.

## CAN definitions and shift configuration

A read-only reconciliation compared a community Model 3/Y DBC labelled `2026.26.6` with retained gateway and drive-inverter reference schemas and passive observations. Selected monitoring layouts agreed, while other configuration and user-interface fields differed or were absent. The DBC stated that it retained legacy definitions, and shared provenance between two data sources means agreement is not automatically independent validation. A valid interpretation needs the matching vehicle, version, bus, identifier, multiplexed page and payload layout.

In a separate analysis of previously recorded configuration messages, all 37 shifter-bearing frames in the available recordings decoded as the `STALK` enum according to a pinned Model Y 2026.26.6.5 reference schema. The recording metadata and installed firmware were not independently verified; this does not establish why Auto Shift is accepted or rejected, or prove a change in vehicle behaviour. No raw recordings are published in this repository.

## Switched Ethernet and gateway reference analysis

Static comparison of a reference gateway's switch-table handling against a separately sourced automotive switch SDK found a strong family-level match. Under that SDK's interpreted action encoding, examined zero-valued action words corresponded to a bypass action, rather than an explicit drop action. The exact fitted silicon was not established and overall network forwarding also depends on match selection, other rules and port/VLAN policy. Neither the table decoding nor the SDK comparison establishes that any particular Ethernet packet reaches infotainment or changes permissions on a car.

## Diagnostic interface software

Offline analysis of an IQMaxPro Windows installer identified host-side device discovery, configuration, local network presentation and remote diagnostic forwarding. The installer included a Realtek USB Ethernet driver path. Those findings describe the inspected host package; they do not establish actual hardware descriptors, all device firmware, CAN protocol implementation, pin switching or a connection to Loki or OdinMode. The target executables were not run and network services were not contacted during that inspection.

## Acceleration and driver-assistance claims

An offline comparison of proposed acceleration overrides found evidence of pedal-map construction, but did not establish an increase in maximum vehicle power for the examined implementations. Some candidate-controller checks were exercised separately; the matching installed controller, accepted power envelope and controlled measurements remained unresolved. A historical, independently attributed paid-Boost measurement does not validate unrelated override implementations.

For touchscreen eligibility, driving visualisation and Autopark research, see [the research inventory](research-inventory.md). A user-interface change, simulated input or submitted message is not by itself proof of controller acceptance, driving-assistance engagement or physical vehicle behaviour.

## Infotainment climate simulation

One climate worker experiment used mock centre-display and cluster-display endpoints. The worker's simulated feedback changed and was restored in that environment. No Tesla firmware process or D-Bus daemon was started for the test, and the result does not establish a physical HVAC change.

## Filesystem comparison

The offline filesystem study compared selected upstream `libblkid` and `exfatprogs` source versions with artifacts from the available firmware research. It remained unfinished: source differences require correlation with the exact Tesla binaries, a complete call graph and impact validation. Neither the presence of a difference nor a version string establishes a vulnerability, a missing security fix or a reachable attack path.

## Other implementation studies

The collection also includes reference-code research into T2CAN-style software and host-side Smart Shift components, plus analyses of display/configuration routing and capture-tool behaviour. A host-side test or simulated receiver is not proof of real-vehicle interoperability, a hardware installation or a successful safety-critical operation. Hardware validation was not established in the records reviewed for this inventory.

Related public references include the community [Tesla CAN Signal Database](https://github.com/talas9/tesla-can-signal-db), the [Tesla APE research project](https://github.com/talas9/tesla-ape-research) and [T2CAN Universal Unlock](https://github.com/06066060606060/t2can-universal-unlock). These are separate projects and may cover different artifacts, vehicles or versions.
