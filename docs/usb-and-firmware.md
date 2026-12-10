# MCU2 USB handling, Tesla ODIN and update evidence

This note records bounded, offline static and isolated virtual-machine investigations into USB handling in a Tesla Intel MCU2 infotainment image. It describes **Tesla's installed components**, not a demonstrated OdinMode or CoilShift installation mechanism. Tesla ODIN, the aftermarket OdinMode product and CoilShift are separate entities.

## Artifact and method

| Item | Identity |
| --- | --- |
| Firmware | Intel MCU2 `2026.26.6.1.mcu2` |
| Firmware SHA-256 | `26a3050de74a13490b038cbce1d89d459aa231c46195c8eca883131c8bc28600` |
| Kernel identification | `5.4.302-PLK` in the examined image |
| Technique | Read-only inspection of extracted image files, retained symbols, configuration, x86-64 disassembly and references; selected files were compared by hash to members from the original image. |

All paths below are **paths inside that image**, not files supplied in this repository. Address values are ELF link-time virtual addresses in the identified binary, not live addresses or source-code line numbers. These results do not establish runtime behavior on a vehicle, blanket behavior for all update packages, or equivalence to MCU3/Ryzen or another firmware version. Firmware, private data and proprietary binaries are not included here.

## USB update media: mount is not installation

The recovered path distinguishes media classification and availability from starting an update:

```text
Mounted filesystem
  -> mounterd classifies update content
  -> update location and local file-server handling
  -> availability notification to firmware-install UI
  -> separately initiated update-start request
  -> firmware job request and package-specific verification
```

The arrows summarise static call/configuration evidence and do not represent a recorded live transaction. The backend implementation, full USB-job-to-package transformation and actual job acceptance were unavailable.

### Media classification and the local file server

The stripped `/usr/bin/mounterd` binary has separate handling for several media categories. An analysed classifier at `0x3941c` examines mounted entries and distinguishes map- and firmware-update cases. A later update-mount path selects `/mnt/update` and calls `mount()` with flags corresponding to read-only, `nosuid`, `nodev` and `noexec`. These properties describe that recovered path; they do not establish that every mounted device uses the same policy or that a parser cannot process malformed input.

The service-control branch checks the existence of `/mnt/update` and selects an action for the installed `usbupdate-server`. The directory-existence check is not independent proof of a valid mounted package. The server's installed configuration serves update content locally; serving a resource is not evidence that a browser loads it or that code executes.

Evidence anchors:

| Image artifact | Anchor | What it supports |
| --- | --- | --- |
| `usr/bin/mounterd` | classifier `0x3941c`; update mount state `0x7bca0`; mount call `0x37a9f` | Classification and mount handling, not package acceptance. |
| `usr/bin/mounterd` | service-control branch around `0x7a9a5`; fixed `usbupdate-server` helper `0x7d5d2` | A local service-management path, subject to its conditions. |
| `etc/sv/usbupdate-server/` | installed service and startup configuration | How the image configures the service, not proof it was running. |

### The separate start request and verification

In `usr/tesla/UI/lib/libQtCarGUI.so.1.0.0`, `AboutControlsPanel::setupControls()` constructs an **Install USB Software Update** button. `AboutControlsPanel::usbFWButtonReleased()` invokes the asynchronous start-update interface. The reviewed UI gates the button's visibility through Service Mode Plus. The handler implementation does not itself establish that every possible caller was authorised or that a human necessarily pressed the button.

In `usr/tesla/UI/bin/QtCarFirmwareInstall`, `FirmwareInstallImpl::startUSBFWUpdate()` reaches `USBFirmwareManager::startUpdate()` and its job-request code. In the recovered configuration, the logical firmware hostname resolves to loopback and the local `opt/hermes/hermes_proxy` rewrites and forwards the request to a configured HTTPS firmware API. Configuration and call tracing establish the intended route, not successful transport, authentication, backend acceptance or actual installation.

The inspected Go updater contains a primary-firmware signature check using built-in OTA public keys. Its fused-device policy requires the production-key verification path. Some secondary or cache paths use different policies; no universal conclusion about every update type follows.

| Image artifact | Analysis anchor |
| --- | --- |
| `usr/tesla/UI/lib/libQtCarGUI.so.1.0.0` | `AboutControlsPanel::setupControls()` at `0x2d128c0`; `usbFWButtonReleased()` at `0x2d09140`. |
| `usr/tesla/UI/bin/QtCarFirmwareInstall` | `FirmwareInstallImpl::startUSBFWUpdate()` at `0x2130e0`; `USBFirmwareManager::startUpdate()` at `0x2273d0`. |
| `usr/tesla/UI/lib/libQtCarUtils.so.1.0.0` | `NetUtils::makeFirmwareUrl()` at `0x4c5870`. |
| `etc/hosts`, `opt/hermes/hermes_proxy`, `etc/RunHermes.vars`, `etc/hermes-urls.vars` | Inspected resolution, local routing and upstream configuration; backend policy is unavailable. |

**Address comparison:** these addresses refer to functions in `QtCarFirmwareInstall`. The similarly named `FirmwareInstall::startUSBFWUpdate` and `USBUpdateManager::startUpdate(bool)` in the separate GUI library are different functions in a different binary. Their addresses cannot be substituted for, or used to disprove, the installer binary's symbol addresses.

The reviewed start handler did not itself demonstrate a Service Mode Plus check; other surrounding process, service and network controls remain relevant. Static inspection alone does not establish unauthorised reachability, an authorisation flaw or a bypass.

## Tesla's installed ODIN and its USB-listing task

The image includes Tesla's diagnostic ODIN engine and an installed diagnostic bundle. Its service launcher, `etc/sv/odin-engine/run`, checks for the existing bundle and starts an installed engine entry point. The reviewed launcher does not contain a dependency on a USB mount. This is an installed diagnostic service startup path, not an aftermarket installer trace.

Two image members provide an especially relevant example:

| Firmware member | Observed content |
| --- | --- |
| `opt/odin/odin_bundle/odin_bundle/networks/Common/tasks/TEST-BASH_ICE_X_LSUSB.py` | A task titled `USB Devices List`, with Model S/X metadata, names configured local and remote diagnostic principals and references the subnetwork below. |
| `opt/odin/odin_bundle/odin_bundle/networks/Common/lib/ICE_INFO_LSUSB.py` | A diagnostic graph contains an action running the installed `/usr/bin/lsusb` and processes its output. |

These are static task definitions. They establish neither that USB insertion invokes the task nor that an attached device may request it. Named principals are metadata, not proof of how effective authentication or authorisation operates in a running vehicle. The task title or description also should not be treated as evidence that its graph performs every operation its wording might imply.

The same image's Model S and Model X `opt/odin/data/*/interfaces.yaml` files list a `tcpdump_pcap` service. Its ODIN AppArmor policy in `etc/apparmor.d/abstractions/tesla/odin/odin-base` permits reads of specifically named archive files under `/mnt/usb/tcpdump/` and access to a `byte_uploaded` marker in that directory. This is a configured USB-file-access lead, not proof that the service ran, consumed a particular file, executed code, or was used by an aftermarket product. Actual mount permissions and runtime policy also matter.

Tesla's public [Service Mode release notes](https://service.tesla.com/docs/Public/ServiceMode/release-notes.html) use the ODIN name in Tesla's diagnostic context. That naming does not establish a connection to the independent OdinMode product.

## Other USB content consumers

The image contains ordinary USB media handling. In `usr/tesla/UI/lib/libQtCarGUI.so.1.0.0`, `MediaV2::MediaImageCache::loadImage` recognises `usb://` image resources, and `USBViewController::onFetchImage` constructs a media-image request. The same cache references a temporary album-art filename. The installed media library contains artwork retrieval and indexing symbols. These observations support a media-artwork explanation; they do not establish the exact input, insertion-triggered execution, a vulnerable decoder or an aftermarket bootstrap.

Other identified consumers include filesystem metadata and a configured USB microphone helper. Imports and service-policy files are useful for identifying future review targets, but are not evidence of parser memory safety, effective live process privileges or an actual device transaction.

The public Tesla [Linux source release](https://github.com/teslamotors/linux) is useful context when a source tree and configuration can be matched. A Linux version, an unrelated Tesla kernel configuration or the presence of a driver alone does not establish the behavior of a different hardware generation or a USB accessory's advertised interface.

## Isolated x86-64 USB lab

**Original-kernel observation:** An offline QEMU x86-64 virtual machine booted the examined MCU2 `2026.26.6.1` image's original `5.4.302-PLK` kernel with its dm-verity-verified firmware root. In a later virtual storage run, a read-only emulated USB disk progressed through the storage driver to a block disk. Diagnostic tracing attributed reads of that disk to original `udevd` workers, Tesla `mounterd`, and an `fsck.vfat` child. A follow-up trace recorded the child process starting and `mounterd` entering connection and mount system calls.

These are observations in an incomplete emulated environment, not on a physical vehicle. Diagnostic boot arguments were used to collect the traces; missing hardware and services caused unrelated errors. The traces do not identify the notification mechanism or connection destination, and lack the arguments and return values needed to prove a successful mount. They do not demonstrate an application launch, vulnerability, aftermarket-product mechanism or behavior on a different MCU. No firmware files, raw vehicle captures or personal data are included in this repository.

**Separate instrumented rebuilds:** Two x86-64 builds based on Tesla's public [`amd-5.4` source](https://github.com/teslamotors/linux/tree/a3b2ab966b1c8dc105c49d3fb41950c023c0c844) at version `5.4.265` booted a separate minimal BusyBox lab environment in QEMU. These builds have source, configuration and toolchain differences from the examined vendor `5.4.302-PLK` kernel. Their attempts to boot the embedded vendor init failed; they did not reach Tesla userspace. The laboratory boots are therefore not faithful rebuilds of the original kernel and do not independently prove a vulnerability.

## Product attribution and open questions

The reviewed [OdinMode product information](https://odinmode.com/) describes an aftermarket USB product but did not supply an authentic descriptor set or identify a receiving Tesla service. CoilShift's [public extension repository](https://github.com/ivan-prodanov/coilshift-repo) describes extension packaging and related integration; it did not establish the private engine's first privileged launch path.

### Reported two-device distinction

A researcher reports that OdinMode described two devices: one connects by USB and another connects at the MCU's X170 connector. According to that reported statement, the X170-connected device is needed for the vendor's claimed persistent salvage Supercharging, EAP and power-unlock features. This is a second-hand vendor claim, not an independently verified product specification or functional test; it does not establish which device provides initial access, what protocols are used, whether any feature works, or whether a particular effect persists without hardware.

Tesla's [Model 3 SOP7 connector reference](https://service.tesla.com/docs/Model3/ElectricalReference/prog-187/connector/x170/) identifies X170 as an MCU connector and lists vehicle CAN connections for that configuration. Tesla's [Model X SOP13 connector index](https://service.tesla.com/docs/ModelX/ElectricalReference/prog-191/connector/index.html) also lists X170 at the MCU and gateway. Connector functions and hardware vary; these references do not establish the exact product connection or protocol on another vehicle. A connector having CAN wiring does not prove that OdinMode sends CAN messages, triggers ODIN, unlocks Ethernet or shares Loki's method.

#### Could the X170 device affect a gateway over CAN?

Tesla's [Model Y SOP6 vehicle CAN schematic](https://service.tesla.com/docs/ModelY/ElectricalReference/prog-202/diagram/2023.2_ModelY-SOP6.pdf#page=9) also shows vehicle CAN at the MCU connector, labelled X170 for left-hand-drive and X170A for right-hand-drive on that drawing. This supports physical CAN access as a possibility on those configurations, not a claim about a particular vehicle or device. The exact bus, wiring, connector designation and device attachment must be established for the relevant model and build.

One hypothesis is that the accessory observes or exchanges CAN traffic, possibly influencing vehicle state or interacting with diagnostics. Another is that a device remains installed and continuously mediates messages rather than making a permanent configuration change. It could also participate in a change stored elsewhere. The reported word “persists” does not establish whether an effect survives sleep, a reboot, an update, or removal of the X170 device. None of these proposed mechanisms is demonstrated for OdinMode. Its [public product page](https://odinmode.com/products/odin) advertises USB installation and features but does not establish the X170 device's protocol or a gateway-unlock mechanism.

An independent product vendor, [Loki, claims](https://lokidiagnostics.com/loki-2-7-0/) its diagnostic Ethernet access can be opened via CAN with displays on, and lists examples it says it tested. This is a vendor claim, not a verified mechanism or evidence that OdinMode uses the same method. Tesla separately documents a [temporary Service Mode gateway unlock](https://service.tesla.com/docs/Model3/ServiceManual/2024/en-us/GUID-E397A23B-E52A-4C7C-81DB-A7C5F2B51B69.html). A diagnostic gateway state, Ethernet port access, feature entitlement changes and the MCU's ODIN `seceth` request are different things; none automatically proves the others.

The [existing MCU2 seceth trace](seceth-can-trace.md) found CAN-related signal handling and a separate request path, but no demonstrated physical-CAN trigger of that request. A separate static scan of a Model-Y-associated 2026.26.6.5 gateway did not find direct matches between examined CAN callbacks and UDP diagnostic handlers; indirect or dynamic routes were not excluded, and that gateway image was not established as paired with the MCU2 image. No physical-device test or traffic capture establishes what the reported X170 accessory actually does. Identifying its connected interfaces and comparing passive, time-aligned observations with the device present and absent would help distinguish hypotheses, subject to hardware and vehicle-specific constraints.

#### X170 compared with X179

For Model Y SOP7, Tesla labels X170/X170A as MCU connectors and [X179 as a CAN port](https://service.tesla.com/docs/ModelY/ElectricalReference/prog-217/connector/index.html). The [X179 reference](https://service.tesla.com/docs/ModelY/ElectricalReference/prog-217/connector/x179/index.html) lists vehicle, chassis and party CAN plus ground; it lists no power supply in that configuration. These network names overlap with networks available at MCU connectors in some builds, but their exact topology must be checked for the vehicle. X179 should not be confused with the distinct [X181 third-party OBD interface](https://service.tesla.com/docs/ServiceBulletins/External/CD/CD-20-17-001_Model_3Y_Third-Party_CAN_Bus_Interface_R5.pdf).

Possible reasons for choosing the MCU connector include proximity to the MCU, access to power or other MCU wiring, and the possibility of an inline harness affecting an MCU-facing connection. An inline device would require suitable wiring and a device designed for that role; simply tapping X170 does not establish interception, special privileges or a bypass. Another possibility is product packaging or compatibility. These are alternatives to investigate, not established reasons for OdinMode's choice. X179 may itself provide suitable CAN access, potentially to more than one network; neither connector implies a gateway unlock.

For a more specific comparison, Tesla's Model Y SOP6 diagrams show X170/X170A carrying [vehicle CAN](https://service.tesla.com/docs/ModelY/ElectricalReference/prog-202/diagram/2023.2_ModelY-SOP6.pdf#page=9), [chassis CAN](https://service.tesla.com/docs/ModelY/ElectricalReference/prog-202/diagram/2023.2_ModelY-SOP6.pdf#page=7), and separate [MCU primary and dGPU power feeds](https://service.tesla.com/docs/ModelY/ElectricalReference/prog-202/diagram/2023.2_ModelY-SOP6.pdf#page=44). The same build's [X179 reference](https://service.tesla.com/docs/ModelY/ElectricalReference/prog-202/connector/x179/) lists vehicle, chassis and party CAN and ground, with no power feed listed. This makes power access and an MCU-facing harness plausible distinguishing factors, not proven uses. Ground and redundant power should not be assumed to be on X170; the same schematic shows redundant power on another connector.

The SOP6 [diagnostics diagram](https://service.tesla.com/docs/ModelY/ElectricalReference/prog-202/diagram/2023.2_ModelY-SOP6.pdf#page=12) places MCU diagnostic Ethernet at X173/X173A and its cabin diagnostic connector, separate from X170/X170A. This does not exclude a CAN-mediated state change or some other device connection, and does not establish the mapping on other builds. The device's actual wiring, communication, and any difference in gateway state remain unknown; verify the vehicle configuration and inspect an authentic harness before drawing conclusions.

#### Tracing the CAN paths in Model Y SOP5 and SOP6

The Tesla Model Y [SOP5 interactive wiring diagrams](https://service.tesla.com/docs/ModelY/ElectricalReference/prog-201/interactive/html/index.html) show the MCU and X179 vehicle-CAN connections entering different ports on the right body controller. In the right-hand-drive example, the X170A chassis connection traverses a left-body-controller passthrough and reaches the right body controller; the X179 chassis connection reaches a separate right-body-controller connection. The [SOP6 RHD vehicle-CAN drawing](https://service.tesla.com/docs/ModelY/ElectricalReference/prog-202/interactive/html/index.html?page=8) differs: X170A also shares an external splice with VCLEFT, as detailed below.

The external diagrams do not establish the internal electrical relationship between those right-body-controller connections. Common CAN labels and a passthrough through the left controller do not establish uninterrupted electrical continuity through the right controller, nor prove an active gateway or filter. Whether the two locations share one electrical segment remains unresolved; a suitable non-invasive comparison or authoritative internal topology would be needed. No vehicle testing was performed, and the result must be scoped to a verified vehicle build and steering configuration.

Tesla's [Model Y terminology](https://service.tesla.com/docs/ModelY/ServiceManual/en-us/GUID-E5D5D11C-28E3-4E83-8710-EA8854AF9AE1.html) expands VCLEFT and VCRIGHT as Vehicle Controller – Left and Vehicle Controller – Right. In this context these correspond to the left and right body controllers in the wiring diagrams. The [Service Mode CAN view](https://service.tesla.com/docs/Public/ServiceMode/service_mode_user_guide.pdf#page=38) presents the controllers on named CAN buses, but is not an internal PCB connectivity diagram.

**Visually verified SOP6 RHD vehicle-CAN splice:** Tesla's [interactive SOP6 vehicle-CAN drawing](https://service.tesla.com/docs/ModelY/ElectricalReference/prog-202/interactive/html/index.html?page=8) shows the X170A MCU pair and the VCLEFT X037 pair joining the same external splices. VCRIGHT X057 and the Autopilot ECU also branch at those splices. In this drawing, X170A therefore has a physical vehicle-CAN wire path to VCLEFT that does not first traverse VCRIGHT electronics. This corrects the earlier incomplete implication that reaching VCRIGHT was the only MCU path. It does not establish diagnostic command acceptance, an OdinMode or Loki implementation, or whether X179 reaches the same segment through VCRIGHT.

In the [SOP5 RHD drawing](https://service.tesla.com/docs/ModelY/ElectricalReference/prog-201/interactive/html/index.html?page=9), the MCU and VCLEFT vehicle-CAN pairs instead enter separate VCRIGHT contacts, with no equivalent external splice shown. Tesla's current [SOP5 interactive diagnostic schematic](https://service.tesla.com/docs/ModelY/ElectricalReference/prog-201/interactive/html/index.html) labels X179's pair `VH CAN` and its connection at VCRIGHT `VEHICLE_CAN`. An older indexed [SOP5 PDF](https://service.tesla.com/docs/ModelY/ElectricalReference/prog-201/diagram/2023.4_ModelY-SOP5.pdf#page=12) instead labels the X179 end `BD CAN`; neither the naming discrepancy nor the matching current labels establishes the internal topology or filtering. The internal VCRIGHT electrical relationship and any filtering remain unknown. The selected vehicle's actual pack construction and wiring revision must be verified before applying either drawing; the SOP6 finding is not a universal Model Y conclusion.

[talas9's CAN signal database](https://github.com/talas9/tesla-can-signal-db) maps several VCLEFT messages to vehicle CAN in its Model Y 2026.26.6.5 gateway-derived data, and describes logical gateway routes between buses and Ethernet. These mappings identify possible message traffic, not the physical X170/X179 attachment points, VCRIGHT's internal wiring, or a filter between them. The repository's PARTY assignment is explicitly inferred. Neither this dataset nor the available local reference images establish whether VCRIGHT filters communication from X179 to X170 or makes one connector more capable.

An older [Loki connection guide](https://dev-srv.tlkeys.com/storage/files/diagnostic-tools/LOKI/LOKI-USER-GUIDE.pdf#page=8) recommends an X170-connected adapter to access required Model 3/Y CAN buses and shows [the connector and cable](https://dev-srv.tlkeys.com/storage/files/diagnostic-tools/LOKI/LOKI-USER-GUIDE.pdf#page=9). This corrects any earlier impression that no Loki source identifies X170. The guide does not prove active interception, a specific CAN filter, or the method of its later Ethernet-unlock workflow; its compatibility and claimed diagnostic-port limitations are not established for every build.

A third-party [vehicle-electronics overview](https://zeeklog.com/zui-xin-dian-zi-dian-qi-jia-gou-eea-diao-yan-3) illustrates a Model 3 right body controller (figure 23), while a separate [teardown article](https://www.eet-china.com/mp/a175093.html) shows multiple Tesla body-controller boards. The pictured revisions are not established as matching a particular SOP5 Model Y controller, and the material does not trace the relevant CAN contacts or document filtering. A report that some features use an X170 man-in-the-middle is a useful but unverified lead. A passive tapping harness is not sufficient to prove an active two-sided interceptor; mediating an MCU-facing branch also does not automatically suppress a sender elsewhere on the shared bus. Neither the accessory nor its affected signals have been independently identified here.

Further teardown sources include [a Model 3 controller disassembly](https://www.eet-china.com/mp/a147714.html), whose figure 13 is labelled as a right body-controller board and marks a CAN-transceiver region, and a [Model Y teardown video](https://www.youtube.com/watch?v=NOjvYOEaja4) covering left and right controllers. These older boards have not been matched to the relevant SOP5 hardware revision; neither source identifies the X057-to-X050A traces or proves filtering. A reader reports that some EAP-related functions can be enabled without a man-in-the-middle but prefers one, while warning that a failing device can interrupt vehicle functions. These are attributed observations, not a proven OdinMode implementation or a general ranking of approaches. An unrelated [bench CAN bridge](https://github.com/abdullahalhamidi/Tesla-Can-Communication) describes no hardware bypass and an interrupted link on reset or power loss; it illustrates a possible design-dependent failure mode rather than an observed OdinMode behavior.

An existing offline analysis of a candidate Model Y 2026.26.6.5 VCRIGHT firmware image identifies application-level CAN receive and decoding logic; it neither traces the physical X057/X050A conductors nor establishes the actual installed controller firmware. A review of available capture descriptions did not identify a simultaneously recorded, confirmed X170/X170A and X179 pair. These findings do not determine whether either chassis or vehicle CAN connection shares electrical continuity. Even matching simultaneous decoded messages would support shared traffic, but forwarding could produce matching traffic on distinct electrical segments; physical continuity requires appropriate hardware evidence. The precise vehicle wiring revision and controller hardware must also be identified.

## Reported China-market USB security fix

Tesla's China [Model 3](https://www.tesla.cn/ownersmanual/model3/zh_cn/index.html) and [Model Y](https://www.tesla.cn/ownersmanual/modely/zh_cn/index.html) owner manuals are labelled software version `2026.26.300.12`. This establishes a version label in those manuals, not the contents of the corresponding release notes or deployment on every vehicle.

A [third-party news report](https://inf.news/en/digital/fda08c72a471a99d7376391c21b6ac7a.html) attributes to that version a fix for unauthorized command execution involving a specially crafted USB drive. The original Tesla release note and a technical advisory were not independently verified; a [release-note aggregator](https://www.notateslaapp.com/software-updates/version/2026.26.300.12/release-notes/) lists general security improvements without that USB-specific detail. Treat the specific issue as a reported lead, not independently confirmed technical evidence.

If the report is accurate, it makes the broader hypothesis that a USB input could reach a vulnerable consumer worth continued investigation. It does not identify the affected component, privilege, required conditions, products or affected versions. In particular it does not establish that the inspected Intel MCU2 `2026.26.6.1` is affected, that the normal signed-update path was bypassed, or that OdinMode, CoilShift, ODIN, CAN or MCU recovery is involved. The relevant version-matched fixed and pre-fix artifacts and an authoritative technical description were not available for comparison.

The research has **not established**:

1. The USB interfaces, protocol or payload used by a particular OdinMode device revision.
2. A path from that device to the installed Tesla ODIN task, USB update service or any other identified receiver.
3. Automatic installation from insertion, an unsigned primary update, arbitrary code execution, persistence or a vulnerability.
4. The CoilShift core engine's bootstrap or a shared implementation with OdinMode.
5. Equivalence of these findings with MCU3/Ryzen, other versions, or recovery mode.

Authentic device descriptors or implementation evidence could identify interfaces. A device-to-host trace or authoritative specification would additionally be needed to connect those interfaces to a Tesla-side consumer. Neither kind of artifact is included here.
