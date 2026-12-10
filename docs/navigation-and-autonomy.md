# Navigation, feature eligibility and autonomy: evidence notes

These are scoped summaries of related offline reverse engineering and simulator studies. Hardware generations and software versions differ across entries. Firmware, disassembly, capture files and original reports used for the internal analysis are not published in this repository, so a reader cannot independently reproduce every finding from this page alone. Public research sources are linked where available. No live vehicle operation is described here.

## Navigation location and country data

**Reference:** Intel MCU2 `2026.26.6.1`, static analysis. Firmware components examined included `/usr/bin/rgeo`, `/usr/bin/rgeod`, `QtCarTMServer`, `libQtCarVAPI` and `libQtCarGUI`.

- The traced path passes coordinates through a D-Bus country-lookup request. A successful completion writes `NAV_vehicleCountryCode` and its update timestamp. The examined lookup uses embedded country-polygon data.
- A separate `TMLocalizer` path writes `INAV_vehicleCountry` from current-edge/map-match processing. An earlier incomplete symbol inventory had reported this name as not found; the newer specific-image analysis supersedes that result.
- The GUI-side sender reads the NAV code and timestamp and assembles a vehicle UI message sent via UDP/IP to two components called “Turbos” in the implementation. This is not, by itself, a CAN frame or evidence that an Autopilot controller accepts or uses the country value.
- The exact bridges, if any, among `INAV_vehicleCountry`, `NAV_vehicleCountryCode`, `NAV_vehicleCountry`, `GUI_navVehicleCountry`, configured `VAPI_countryCode` and map-region configuration remain unproven. They must not be treated as interchangeable because of similar names.

The lookup trigger, update interval, restart and persistence behaviour, receiver interpretation and corresponding Ryzen/HW4 implementation remain unknown. An isolated reference-code test observed a false FSD eligibility result with several inputs false despite a changed configured country value; this is bounded evidence against claiming that one country field is sufficient, not a complete list of eligibility requirements.

## Managed features, map support and GUI eligibility

**Reference:** examined ICE touchscreen binaries; newer target-equivalent AMD/HW4 executables were not available. A traced `FeatureConfigManager` path parses a managed configuration response into GUI configuration values and applies the feature map. In that reference, relevant support values, hardware capability and location/map inputs feed separate GUI eligibility checks. A stored value, displayed warning, UI selector and a downstream controller's accepted state are separate observations.

The independently published [APE research project](https://github.com/talas9/tesla-ape-research) describes related maps-support paths and diagnostic observations. Its warnings and reference binary analysis do not identify the current HW4 rejection predicate. An older source binary, a newer signal catalogue and a reported vehicle result must not be combined into an unstated version match.

### What an X170 inline accessory might affect

A two-sided device on an MCU-facing CAN branch could, in principle, alter the information that reaches that endpoint. Relevant categories to investigate include vehicle feature configuration, geography or map eligibility, and driver-assistance status. These are hypotheses about possible roles, not identified modifications made by OdinMode. We have no authenticated capture of its X170 traffic or matching receiver-side validation, and a change shown in the UI is not proof of a changed entitlement, accepted request, or working driving function.

Names such as “Advanced EAP” can describe different things. For example, an unrelated [community project's description](https://github.com/06066060606060/Advanced-eap-eu-unlock) uses that name for turn-signal automation during a vehicle-requested lane change and separately states that one traffic-light feature requires an existing subscription. This is the project's claim, not proof that it obtains an EAP entitlement or that OdinMode uses the same technique. The exact requested feature, initial entitlement, vehicle firmware, and actual downstream behaviour need to be established separately.

## Auto Shift and broadcast overlays

**Reference:** retained 2024.27.25 HW3 Autopilot binaries, plus offline inspection and host-level tests of an accessory source snapshot. The inspected accessory transforms and retransmits selected broadcast frames; it is not thereby shown to persistently change the gateway's underlying configuration.

The HW3 native proposal emitter's examined chassis predicate is constructed using a locally parsed configuration file. A traced live preference input did not establish a direct replacement for that independent predicate. A broader path through configuration generation and startup is unresolved, as are equivalent inputs and gates on current HW4 hardware. Pure source-transform tests do not establish acceptance by a receiving vehicle ECU or a working Auto Shift feature.

## Autopark capability

**Reference:** 2026.26.6.5 ICE GUI and VAPI static analysis. Feature configuration registers an Autopark-disabled input, and the reference implementation's general capability helper consults it alongside other conditions. An outgoing general Autopark-enable signal is assembled from several capability inputs.

This is evidence of a general feature pipeline. It does not identify a specific unlock for Actually Smart Autopark, prove that a parking-space button appears, or establish downstream acceptance and behaviour. The effective server-delivered feature settings and current-vehicle policy were not observed in that static analysis.

## Planner selection, city mode and visualisation

**Reference:** 2024.27.25 HW3 `mission_planner`, controller and UI producer code; a separate Intel display receiver was used in controlled simulation. No current HW4 equivalence was established.

Static tracing distinguishes running city tasks, choosing city behaviour, the planner's resulting output, and a display-facing Drive-on-Navigation state. These are separate decisions. One inspected planner path can run city tasks without selecting city behaviour, so a task-running indicator is not proof of an engaged driving feature. A selected output is derived through additional conditions whose field semantics remain partly unknown.

In a mixed-version, isolated simulation, a synthetic Drive-on-Navigation status affected an internal city-streets indicator. A separate visualisation input changed its corresponding decoded/shared-state Boolean. Neither experiment supplied a complete, valid driving scene; screenshots showed no usable road/lane scene, and the visual effect in a real vehicle remains untested. The simulation does not establish FSD engagement, an entitlement change or real planner output.

## Summon heartbeat handling

**Reference:** a retained HW3 Autopilot receiver binary, static inspection only. On the analysed valid-input path, its stored heartbeat-change time updates when a received counter value differs from the prior value; repeated identical values do not refresh that timestamp. This observation is limited to that receiver path and does not establish a complete Summon protocol, successful operation or modern-firmware behaviour.

## Map signature comparison

**Reference:** ICE 2026.26.6.5 verification implementation and two selected map-package versions in an offline controlled comparison. The original older map passed the tested signature-equation check. Separate one-byte changes to its filesystem timestamp and to post-filesystem padding caused that check to fail with the original signature retained.

Those controlled cases do not prove how every package or updater branch behaves, nor do they explain the installation method of a third-party product. The packages and verifier are not distributed here.

## How to read these results

An observed field, a static producer, a simulated GUI response and a physical vehicle action are different kinds of evidence. A valid claim about a current vehicle requires compatible hardware, firmware, mapping and state; a single sender-side or UI observation cannot substitute for a receiver-side event. The [CAN signal database](https://github.com/talas9/tesla-can-signal-db) itself distinguishes model and firmware, separates bus mappings from Ethernet-side IDs, and marks some Party-bus mappings as inferred.
