## Certification
* No Specs

## Data Center
* No Specs

## Hardware Management

### Specs and Designs

This page contains links to the Specs ad Designs for the OCP Hardware Management Project
* LAVA LMP

More information about LAVA LMP can be found at:
* <https://github.com/opencomputeproject/lava-lmp-firmware/subscription>
* <https://github.com/opencomputeproject/lava-lmp-lmpd/subscription>
* DRAFT of the Open Hardware Machine Management Specifications v1.01 (PDF)

OCP Hardware Management Specification: Remote Machine Management v1.01 Draft: 02-25-2014
* <http://files.opencompute.org/oc/public.php?service=files&t=125cdfa0c090cb2106d8546f08561f6d>

------------------------------------------------------------------------
Charter for the Open Hardware Management Track (PDF)
* Charter for Open Hardware Management Track Draft: 12-28-2011
* <http://files.opencompute.org/oc/public.php?service=files&t=ad23158efca9a37e704046e3cbfdc209>

------------------------------------------------------------------------
DRAFT Charter for Open Hardware Management Track w/Japanese Translation (PDF)
* Proposed track for Open Hardware Management
* <http://files.opencompute.org/oc/public.php?service=files&t=537a0c1930f02319509930768b23c6c3>

------------------------------------------------------------------------
DRAFT Hardware Management Specifications for IPMI

Proposed specifications for the IPMI implementation on any device using IPMI. This includes PDUs, Servers, Switches and Storage devices. The specifications allow a Data Center System Manager uniform remote access to the hardware in the rack. All the specifications have questions in red.

| Specification                                                                                            | Version | Date         | Description                                                                                                       |
|----------------------------------------------------------------------------------------------------------|---------|--------------|-------------------------------------------------------------------------------------------------------------------|
| [OCP ID](http://files.opencompute.org/oc/public.php?service=files&t=3158cab091d0dbd1c4c283a32c7c26f7)    | 0.04    | June 9, 2014 | Identify all OCP specifications implemented by a single IPM Controller                                            |
| [ICAP Base](http://files.opencompute.org/oc/public.php?service=files&t=7e7ae048c1da42ae73f34231759dcebf) | 0.02    | June 9, 2014 | The basic functions of an OCP IPM Controller that a Data Center System Manager depends on                         |
| [ICAP OPTI](http://files.opencompute.org/oc/public.php?service=files&t=c56cbe48527af22e1d9a25f6603edcff) | 0.02    | June 9, 2014 | The identification of XFSP+/QSFP bays and protocol independent monitoring of optical links for XSFP+/QSFP modules |
| [ICAP DRAM](http://files.opencompute.org/oc/public.php?service=files&t=cf741bcdea44720674b98a6f12937db2) | 0.03    | June 9, 2014 | The identification and temperature monitoring of DDR3/DDR4 modules                                                |

OCP Specifications for IPMI

As Data Centers raise room temperatures, potentially on a daily basis, the ICAP OPTI and ICAP DRAM provide feedback on how close the hardware is to the manufacturer define thermal limits.

------------------------------------------------------------------------
DRAFT Requirements for Firmware Update

The draft specification identifies the firmware update requirements that all OCP compliant platforms and devices must adhere to. The Firmware Update solution is for the application the user interfaces and the capabilities of the embedded firmware on the servers, switches and storage devices. The requirements are broken into four sections:

1. General: general firmware update requirements
2. Security: requirements related to the integrity and authenticity of the image
3. Control: requirements related to how firmware updates are controlled
4. Status: requirements related to how/what status is available

[Firmware Update Requirements version 0.2b PDF](http://files.opencompute.org/oc/public.php?service=files&t=c3ee8db5c9e64c1ddecc71fe084afaf0)

## Networking

### Accepted Hardware Specs

Accton AS5712-54X - Leaf Switch
* [Specification, full design package](https://www.opencompute.org/contributions?query=AS5712&page=1)
* Spec status: Final and accepted - Oct 2014
* License: OCPHL - Permissive
* Orderability: Available now
* Contact: Jeff Catlin
* Earlier versions: [v0.07](http://files.opencompute.org/oc/public.php?service=files&t=544efe537b965a72ea21b20024e0f0d6), [v0.06](http://files.opencompute.org/oc/public.php?service=files&t=2c5bee43a0aeb446cb3d94c38f14ba64), [v0.05](http://files.opencompute.org/oc/public.php?service=files&t=19963d187e770fffb772f8410a1d52de), [v0.04](http://files.opencompute.org/oc/public.php?service=files&t=f9b0124dbc9301210428d607eb154260)

Accton ORSA-1RU - Open Rack Switch Adapter
* [Specification](http://files.opencompute.org/oc/public.php?service=files&t=1301b99ae97b74795c57389ab3370131), [full design package](http://files.opencompute.org/oc/public.php?service=files&t=a0cf97ebd494f1c2d50e9bc18fb17c7b)
* Spec status: Final and accepted - Mar 2015
* License: OCPHL - Reciprocal
* Orderability: Available now
* Contact: Jeff Catlin
* Earlier versions: [v0.04](http://files.opencompute.org/oc/public.php?service=files&t=4592acc962ccecb5ca97e5ed8b47059b), [v0.03](http://files.opencompute.org/oc/public.php?service=files&t=3273b372e6242ec02fd8dd239144d458), [v0.02](http://files.opencompute.org/oc/public.php?service=files&t=0ec13dd7a4dcc39f12acaad3c0bb8731)

### Contributed Hardware

Accton - 32x40G, 32x100G
* Latest version/spec: [spec for 32x40G](http://files.opencompute.org/oc/public.php?service=files&t=ad3ec24b8ad61f9cdfab9d9f29291d9f), [spec for 32x100G](http://files.opencompute.org/oc/public.php?service=files&t=e4128c7ecd7e348e4347ca142691b727)
* Spec status: community review - April 13, 2015
* Contact: Jeff Catlin

Facebook Wedge
* Latest version/spec: [Wedge spec](http://files.opencompute.org/oc/public.php?service=files&t=cbc56082857b154a157aa46cdcb4b9b1)
* Spec status: community review - April 13, 2015
* Contact: Yuval Bachar

Alpha Networks - SNX-60x0-486F - 48-port 10G SFP+ & 6-port 40G QSFP Switch
* Latest version/spec: [v0.6](http://files.opencompute.org/oc/public.php?service=files&t=0e8322c5fba84d1c25ef3d7776a4334d), Feb 25, 2015
* Earlier versions: [v0.5](http://files.opencompute.org/oc/public.php?service=files&t=9b974eb745901ee3001e4a9f9b78314f), Sep 24, 2014
* Spec status: Pending (presented to OCP project call Dec 8,2014, presented to OCP IC Jan 29, 2015, OCP IC voting, Apr 2015)
* Orderability: Available Now
* Contact: Robert Chu

Alpha Networks - SNQ-60x0-320F - 32-port 40Gb QSFP TOR/Aggregation Switch
* Latest version/spec: [1](http://files.opencompute.org/oc/public.php?service=files&t=1b5aa6b781e59eac43d77fc91c9783c1) v0.7, Oct 09, 2014
* Earlier versions: [v0.6](http://files.opencompute.org/oc/public.php?service=files&t=e3e531bb8a6b559b4c82d6e5537d6f94), [v0.5](http://files.opencompute.org/oc/public.php?service=files&t=c6822b2b48e45b0103ea1d844eca6212)
* Spec status: Pending (presented to OCP networking workshop, July 21, 2014, reviewed in project call August 11, 2014, presented to OCP IC Sept 25, 2014, OCP IC voting, Apr 2015)
* Orderability: Available Now
* Contact: Robert Chu

Broadcom/Interface Masters Open 1.0 Leaf and Spine Switch specification
* Latest version/spec: [v1.0](http://files.opencompute.org/oc/public.php?service=files&t=cf075e5301bdd97c05a07c5578fa7afc), October 2013
* Spec status: Pending, Last review by Incubation Committee, July 2014, awaiting final license determination by Broadcom
* Orderability: now
* Contact: Eli Karpilovski (Broadcom), Ben Askarinam (Interface Masters)

Mellanox MSX1400OCP
* Latest version/spec: [v1.2](http://files.opencompute.org/oc/public.php?service=files&t=ef3eba141cfdab0a8053bb2394e031de), May 2014
* Earlier versions - [v1.0](http://files.opencompute.org/oc/public.php?service=files&t=67eb5fa13ebbc1cc72fdcedfa5d4e404), [initial](http://files.opencompute.org/oc/public.php?service=files&t=73473e0647997003a44c68b11e6ae819)
* Spec status: Pending, Reviewed by Incubation Committee, awaiting next version from Mellanox (presented May 22, 2014)
* Switch availability: now?
* Contact: Michael Rivers

Intel - OCP ONP Bare Metal Spec 1.0
* Latest version/spec: [v1.0](http://files.opencompute.org/oc/public.php?service=files&t=fd261ca1fb188e8220d6bb332b5e866b), Jan 2014
* Spec status: Reviewed by community, TBD by Intel
* Orderability: now?
* Contact: Michael Miller

## Open Rack

| Title                                                                                                                                                | Version | Date        | Contributor       |                                                                                                      |
|------------------------------------------------------------------------------------------------------------------------------------------------------|---------|-------------|-------------------|
| [Facebook V2 Implementation of Open Rack](http://files.opencompute.org/oc/public.php?service=files&t=261638ba9ffef41f7929b897a6bb95ab)               | 0.91    | Apr-15      | Facebook          |
| [Open Rack V2 277V AC PDU Specification](http://files.opencompute.org/oc/public.php?service=files&t=2ef6ba9f07cb560b1860f13fbad36fea)                | 1.0     | Feb-15      | Facebook          |
| [Open Rack V2 DC PDU Specification](http://files.opencompute.org/oc/public.php?service=files&t=b5b198f7f4b3517ebeb91a2541f42a42)                     | 1.0     | Feb-15      | Facebook          |
| Open Rack V2 Battery Backup Module 3600W Specification                                                                                               | 1.0     | Feb-15      | Facebook          |
| [Open Rack V2 EU 230V AC PDU Specification](http://files.opencompute.org/oc/public.php?service=files&t=ac50bcf6b5c2a673b34659ac2a8db2c9)             | 1.0     | Feb-15      | Facebook          |
| [Facebook Open Rack V2 Power Shelf Specification](http://files.opencompute.org/oc/public.php?service=files&t=fd0852a3f7f16ae1ed6a7e2e1f21bcac)       | 1.0     | Feb-15      | Facebook          |
| [Facebook Open Rack V2 Cubby Sub-Chassis Specification](http://files.opencompute.org/oc/public.php?service=files&t=de8e4ae784e7afaf596b695dac3daa7e) | 0.4     | Feb-15      | Facebook          |
| [Open Rack Standard](http://files.opencompute.org/oc/public.php?service=files&t=78595a633a8ddbdf57d41b3cc24a0803)                                    | 1.2     | Feb-15      | Open Rack Project |

## Server

### Specs and Designs

This page contains links to the current Specs and Designs that have been contributed to OCP.

Link to Server Committee wiki home <http://www.opencompute.org/wiki/Server>

A template specification is located [here](http://files.opencompute.org/oc/public.php?service=files&t=b1a003079fb0b1613949b0108f259e8a) with example chapters and tables. Be sure to ensure that you've got the correct license in place according to your company's submission policies.

**Open CloudServer**

A chassis system that utilizes EIA 310-D 19" racks has been contributed by Microsoft. The system has been built with operational knowledge gained by operating over a million servers. The 12U chassis has dedicated, hard-wired out of band management, phase-balanced power, and high efficiency cooling.

[200px\|thumb\|left\|Open CloudServer (OCS) Chassis](file:Open_CloudServer.png "wikilink")

<table>
<thead>
<tr class="header">
<th><p>Open CloudServer OCS V2 Specification</p></th>
<th><p>Version</p></th>
<th><p>Submit Date</p></th>
<th><p>Contributor</p></th>
<th><p>License</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=795ec754e6c94de697fd79a6404730f1">Chassis</a></p></td>
<td><p>v2.0</p></td>
<td><p>Oct 30, 2014</p></td>
<td><p>Microsoft</p></td>
<td><p>OWFa 1.0</p></td>
</tr>
<tr class="even">
<td><p><a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=7421ce14df325e8c48a2abd93d3d649c">Chassis Management</a></p></td>
<td><p>v2.0</p></td>
<td><p>Oct 30, 2014</p></td>
<td><p>Microsoft</p></td>
<td><p>OWFa 1.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=1c2ed966035b8b83aaeadc80b4a5b356">Blade</a></p></td>
<td><p>v2.0</p></td>
<td><p>Oct 30, 2014</p></td>
<td><p>Microsoft</p></td>
<td><p>OWFa 1.0</p></td>
</tr>
<tr class="even">
<td><p><a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=a3cc433a091c398b9b8c91be84b0e215">Blade NIC Mezzanine</a></p></td>
<td><p>v2.0</p></td>
<td><p>Oct 30, 2014</p></td>
<td><p>Microsoft</p></td>
<td><p>OWFa 1.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=ee9283903f328a46731a0a480ea15c15">Tray Mezzanine</a></p></td>
<td><p>v2.0</p></td>
<td><p>Oct 30, 2014</p></td>
<td><p>Microsoft</p></td>
<td><p>OWFa 1.0</p></td>
</tr>
<tr class="even">
<td><p>Chassis Manager Service Open Source Location
<a href="https://github.com/MSOpenTech/ChassisManager">https://github.com/MSOpenTech/ChassisManager</a></p>
<p>OCS Operations Toolkit Open Source Location</p>
<p><a href="https://github.com/MSOpenTech/OCSOperationsToolKit">https://github.com/MSOpenTech/OCSOperationsToolKit</a></p>
<p>OCS Mechanical Step Files</p>
<p><a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=749387d0a9e9420d7973f5f0db33f832">OCS_Mechanical_120314.zip, 66MB</a></p>
<p>OCS Tray backplane and power distribution board collateral (Chassis Manager, use v1)</p>
<p><a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=66ad36190d19eae3d3cf99e247d1acf8">OCSv2_TBP_PDB.zip, 31MB</a></p></td>
<td><p>v2.0</p></td>
<td><p>Oct 30, 2014</p></td>
<td><p>Microsoft</p></td>
<td><p>OWFa 1.0</p></td>
</tr>
<tr class="odd">
<td><p>Open CloudServer OCS V1 Specification</p></td>
<td><p>Version</p></td>
<td><p>Submit Date</p></td>
<td><p>Contributor</p></td>
<td><p>License</p></td>
</tr>
<tr class="even">
<td><p><a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=f479e4ad3f6ad681befe7c15bd200aaa">Blade</a></p></td>
<td><p>v1.0</p></td>
<td><p>Jan 28, 2014</p></td>
<td><p>Microsoft</p></td>
<td><p>OWFa 1.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=15159413e31833aa7b51d1421d3e89c7">Chassis</a></p></td>
<td><p>v1.0</p></td>
<td><p>Jan 28, 2014</p></td>
<td><p>Microsoft</p></td>
<td><p>OWFa 1.0</p></td>
</tr>
<tr class="even">
<td><p><a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=159797cbb4d43184213dec1fd6156e71">Chassis Management</a></p></td>
<td><p>v1.0</p></td>
<td><p>Jan 28, 2014</p></td>
<td><p>Microsoft</p></td>
<td><p>OWFa 1.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=b6ef7174fe22e054302341aa7cc17d37">JBOD Blade</a></p></td>
<td><p>v1.0</p></td>
<td><p>Jan 28, 2014</p></td>
<td><p>Microsoft</p></td>
<td><p>OWFa 1.0</p></td>
</tr>
<tr class="even">
<td><p><a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=308009baf8641c06c98a8aea71aa666b">NIC Mezzanine</a></p></td>
<td><p>v1.0</p></td>
<td><p>Jan 28, 2014</p></td>
<td><p>Microsoft</p></td>
<td><p>OWFa 1.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=1413b58b026a090ac737851f42c634c9">SAS Mezzanine</a></p></td>
<td><p>v1.0</p></td>
<td><p>Jan 28, 2014</p></td>
<td><p>Microsoft</p></td>
<td><p>OWFa 1.0</p></td>
</tr>
<tr class="even">
<td><p><a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=1b9b3331164c8333598157ff60e0d41e">Chassis Manager Schematics, Board File Collateral (15.9MB)</a></p></td>
<td><p>v1.0</p></td>
<td><p>Jan 28, 2014</p></td>
<td><p>Microsoft</p></td>
<td><p>OWFa 1.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=d3051962a3c7476ca4fbdb70c1b2758b">Power Distribution Board Schematics, Board File Collateral (25.3MB)</a></p></td>
<td><p>v1.0</p></td>
<td><p>Jan 28, 2014</p></td>
<td><p>Microsoft</p></td>
<td><p>OWFa 1.0</p></td>
</tr>
<tr class="even">
<td><p><a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=506893087434256cf1463ed2a4a4de55">Tray Backplane Schematics, Board File Collateral (26.3MB)</a></p></td>
<td><p>v1.0</p></td>
<td><p>Jan 28, 2014</p></td>
<td><p>Microsoft</p></td>
<td><p>OWFa 1.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=ec22483490a2baba3cdc77785c2296c9">Chassis, Tray, Blade Mechanical Collateral (128.7MB)</a></p>
<p><a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=7f252045605c698dc6330460546f10c2">3-D CAD Model of chassis with blade (4.9MB PDF)</a></p></td>
<td><p>v1.0</p></td>
<td><p>Jan 28, 2014</p></td>
<td><p>Microsoft</p></td>
<td><p>OWFa 1.0</p></td>
</tr>
<tr class="even">
<td><p>Chassis management source code, located in GitHub.
<a href="https://github.com/MSOpenTech/ChassisManager">https://github.com/MSOpenTech/ChassisManager</a></p>
<p>All tools to enlist and build are free of charge
(.NET 4.0, VS Express)</p></td>
<td><p>v1.0</p></td>
<td><p>Jan 28, 2014</p></td>
<td><p>Microsoft</p></td>
<td><p>N/A</p></td>
</tr>
</tbody>
</table>

System on Chip (SoC) Servers

The SoC systems are typically a server card that must be installed into a larger platform to operate. These cards could be installed onto a larger "baseboard" with many SoC cards or as a single server into a larger platform. There are storage solutions that utilize a single Micro-Server card.

This section includes the SoC cards and applicable platforms.

| Specification                                                                                                    | Version | Submit Date  | Contributor   | License  | Notes                                                                     |
|------------------------------------------------------------------------------------------------------------------|---------|--------------|---------------|----------|---------------------------------------------------------------------------|
| [Micro-Server Card](http://files.opencompute.org/oc/public.php?service=files&t=ad44fa3d5b3361fc74bb3cec932979b4) | v1.0    | Feb 6, 2015  | Facebook      | OWFa 1.0 |                                                                           |
| [Applied Micro](http://files.opencompute.org/oc/public.php?service=files&t=e7c2ee3aae86d7f35fc6721b9b372b0b)     | v0.3    | Jan 16, 2013 | Applied Micro | TBD      | This specification is not the Micro Server and is not of release quality. |

* Open Rack compatible server design

Following specifications listed are contributed by Facebook, which include server motherboard and chassis compatible to Open Rack and Freedom Triplet.

<table>
<thead>
<tr class="header">
<th><p>Specification Name</p></th>
<th><p>Version</p></th>
<th><p>Submit Date</p></th>
<th><p>Rack Compatible</p></th>
<th><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>Server V1 (Freedom)</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=97a085fe84e16d7d2e950d883838c9ba">Server Chassis and Triplet Hardware</a></p></td>
<td><p>V1.0</p></td>
<td><p>Apr 7, 2011</p></td>
<td><p>Freedom Triplet</p></td>
<td><p>Mechanical specification for Freedom chassis in Freedom Triplet</p></td>
</tr>
<tr class="odd">
<td><p>Server V2</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=935ae31805d3e7a120bf5b0d08db819c">Facebook server Intel Xeon motherboard v2</a></p></td>
<td><p>V2.0</p></td>
<td><p>Apr 11, 2012</p></td>
<td><p>Freedom Triplet
Open Rack V1</p></td>
<td><p>Facebook server specification for Intel Xeon E5-2600 v1/v2 server platform</p>
<p>This server is sometimes called "Windmill".</p></td>
</tr>
<tr class="odd">
<td><p><a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=7bfe9d4b853de08ea8185c36dfb9ad46">Facebook server Intel Xeon motherboard v2 - DXF</a></p></td>
<td><p>V2.0</p></td>
<td><p>Apr 11, 2012</p></td>
<td><p>Freedom Triplet
Open Rack V1</p></td>
<td><p>Facebook server motherboard DXF file for Intel Xeon E5-2600 v1/v2 server platform</p></td>
</tr>
<tr class="even">
<td><p><a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=0ac7ae79abe84b073cd8751597f2e798">Facebook server Intel Xeon motherboard v2 - 3D model (1 of 4)</a></p>
<p><a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=e037a3e953fa8bc7f41d83b545f862d2">CAD Models (2 of 4)</a></p>
<p><a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=bf0a66c77d44825a5331cf7070a4c333">CAD Models (3 of 4)</a></p>
<p><a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=e5c620bd4e9d81d2ec88c39950329e4c">CAD Models (4 of 4)</a></p>
<p><a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=906b01753e84cda9f120865ba70287a8">3-D CAD generated from above source (PDF)</a></p></td>
<td><p>V2.0</p></td>
<td><p>Apr 11, 2012</p></td>
<td><p>Open Rack V1</p></td>
<td><p>3D model of Facebook server 2.0 for Open Rack v1
Use 7-zip tool to unzip the CAD models</p></td>
</tr>
<tr class="odd">
<td><p><a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=dc0c5917aa3fa2a93f00e85c554845a1">Facebook server AMD Opteron motherboard v2</a></p></td>
<td><p>V2.0</p></td>
<td><p>Apr 11, 2012</p></td>
<td><p>Freedom Triplet</p></td>
<td><p>Facebook server specification for AMD Opteron (G34) server platform</p></td>
</tr>
<tr class="even">
<td><p><a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=1dda6f62fd6d6211392d0d34b3c5d2ae">Server sled and shelf specification for Open Rack V1</a></p></td>
<td><p>V0.3</p></td>
<td><p>Jan 16, 2013</p></td>
<td><p>Open Rack V1</p></td>
<td><p>Server system specification for Open Rack V1</p></td>
</tr>
<tr class="odd">
<td><p><a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=d2001e03b4d11befcaf2ba367b06db10">Server Shelf mechanical model for Open Rack v1</a></p></td>
<td><p>V1.0</p></td>
<td><p>Sep 7, 2013</p></td>
<td><p>Open Rack V1</p></td>
<td><p>Mechanical STEP file of Shelf for Open Rack v1 to hold 3x server sleds</p></td>
</tr>
<tr class="even">
<td><p>Server V3</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p><a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=83523ab285d2e8737d1b13e75361f5bb">Facebook server Intel Next Generation Xeon motherboard v3</a></p></td>
<td><p>v3.0</p></td>
<td><p>Jan 1, 2014</p></td>
<td><p>Open Rack V1</p></td>
<td><p>Facebook server specification for Intel next generation Xeon server platform in 2014</p></td>
</tr>
<tr class="even">
<td><p><a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=d48482b8b87a596dd93ac5b80e9fa3a2">Facebook server Fan Speed Control Interface</a></p></td>
<td><p>v0.1</p></td>
<td><p>Jan 14, 2014</p></td>
<td><p>Open Rack V1</p></td>
<td><p>Fan speed control management interface for Facebook server</p></td>
</tr>
</tbody>
</table>

### Peripherals

<table>
<thead>
<tr class="header">
<th><p>Specification</p></th>
<th><p>Version</p></th>
<th><p>Submit Date</p></th>
<th><p>Contributor</p></th>
<th><p>Notes</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>Open Rack Mezzanine Cards</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=2047e49112f6109c0f7e595cc93af8ae">Mezzanine Card for Open Rack (rev 0.5)</a></p></td>
<td><p>V0.5</p></td>
<td><p>Oct 8, 2012</p></td>
<td><p>Facebook</p></td>
<td><p>Defacto standard for the original network mezzanine with a x8 PCIe Gen3 interface</p></td>
</tr>
<tr class="odd">
<td><p>Network Mezzanine v2 compatible with Winterfell/Windmill
<a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=b9b9b1892b8584c52aeaf53bf8706ce0">OCP Mezz 2.0_draft_rev0.40.pdf (3.6MB)</a></p>
<p><a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=8b346f5b008ed989367c118447696884">OCP Mezz 2.0_draft_rev0.40_diff.pdf (4.5MB)</a></p></td>
<td><p>v2, rev 0.40</p></td>
<td><p>8/1/2014</p></td>
<td><p>Facebook</p></td>
<td><p>Specifications accepted by Incubations Committee. Addendums expected as the users develop cards. Major updates over the V0.5 are</p>
<p>1) Expand from x8 to full x16 PCIe bifurcatable to x4 with backwards compatibility to original x8</p>
<p>2) increase board area and volumetric for Dual QSFP+ and Quad SFP+</p></td>
</tr>
<tr class="even">
<td><p>Network Mezzanine v2 Collateral</p>
<p><a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=e52b162949298bbbeb523b1be9fe7731">OCP Mezz 2.0 QSFP Rev1.pdf (0.2MB)</a></p>
<p><a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=5bb39c754ef70abf31df62c9131f5c6c">OCP Mezz 2.0 4x SFP+ Rev1.pdf (0.2MB)</a></p>
<p><a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=9753a416636099978011ce2e3d59cde4">MEZZ_CARD_EASM_05222014.zip (1MB)</a></p>
<p><a href="http://files.opencompute.org/oc/public.php?service=files&amp;t=0628637fe472294db791cd060a5c95ae">MEZZ_CARD_STP_05222014.zip (9MB)</a></p></td>
<td><p>v2, rev 0.40</p></td>
<td><p>8/1/2014</p></td>
<td><p>Facebook</p></td>
<td><p>Collateral</p></td>
</tr>
</tbody>
</table>

* Other EIA-310D Compatible Specifications

| Specification                                                                                                                                                       | Version | Submit Date  | Contributor | Notes               |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------|--------------|-------------|---------------------|
| OCP V1 Boards                                                                                                                                                       |         |              |             |                     |
| [Decathlete Server Board Standard v1 (PDF)](http://files.opencompute.org/oc/public.php?service=files&t=6f093f48a77d948ea2a96b778f932c35)                            | v2.0    | May 31, 2013 | Intel       | Version Independent |
| [Open Compute Project AMD Open 3.0 Modular Server Specification (PDF)](http://files.opencompute.org/oc/public.php?service=files&t=e26e2c4053f3f00d5d5034493b6afdc8) | v0.5    | Apr 15, 2012 | AMD         |                     |
|                                                                                                                                                                     |         |              |             |                     |

### Storage
* Presentations, Specs and Designs

Chair: [Asghar Riahi](mailto:asghar.riahi@seagate.com), Seagate

Links to the current Specs and Designs that have been contributed to OCP.

A template specification is located [here](http://files.opencompute.org/oc/public.php?service=files&t=b1a003079fb0b1613949b0108f259e8a) with example chapters and tables. Be sure to ensure that you've got the correct license in place according to your company's submission policies.
* Storage Presentations

| Title                                                                                                                                                                                                                                                    | Speaker                                    | Date             | Contributor                          | OCP Candidate (Yes/No) |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------|------------------|--------------------------------------|------------------------|
| [Micro Server in Open Vault Storage](http://files.opencompute.org/oc/public.php?service=files&t=e9490f6c90acf10854f77260a8d75287&download&path=/Documents/Mike_Yan_Micro%20Server%20in%20Open%20Vault%20Storage.pdf)                                     | Mike Yan                                   | Jan 28, 2014     | Facebook                             | Yes                    |
| [Dramatic Improvement in Storage Performance by Implementing Vibration Protection Rack](http://files.opencompute.org/oc/public.php?service=files&t=e9490f6c90acf10854f77260a8d75287&download&path=/Documents/GPC%20OCP%20V%20Presentation.pptx)          | Gus Malek-Madani                           | Jan 28, 2014     | Green Platform Corporation           | No                     |
| [Archive & Cold Storage Device Trends](http://files.opencompute.org/oc/public.php?service=files&t=e9490f6c90acf10854f77260a8d75287&download&path=/Documents/OCP_2014_Cold_Storage_JunLiu_JoshTinker-Final.pdf)                                           | Jun Liu & Josh Tinker                      | Jan 28, 2014     | Seagate Technology                   | No                     |
| [Flash for the Future](http://files.opencompute.org/oc/public.php?service=files&t=e9490f6c90acf10854f77260a8d75287&download&path=/Documents/OCP_2014_Fusion-io_Nisha_Gary_v0.5b.pdf)                                                                     | Nisha Talagala & Gary Orenstein            | Jan 28, 2014     | Fusion-io                            | No                     |
| [Rack Storage for Cloud Applications](http://files.opencompute.org/oc/public.php?service=files&t=e9490f6c90acf10854f77260a8d75287&download&path=/Documents/OCP_2014_Manoj%20Wadekar%20Rev%200.3.pdf)                                                     | Manoj Wadekar                              | Jan 28, 2014     | QLogic Corp.                         | No                     |
| [Kinetic Open Storage Platform](http://files.opencompute.org/oc/public.php?service=files&t=e9490f6c90acf10854f77260a8d75287&download&path=/Documents/OCP_2014_Seagate_Hughes.pdf)                                                                        | James Hughes                               | Jan 28, 2014     | Seagate Technology                   | No                     |
| [SMR Host Managed](http://files.opencompute.org/oc/public.php?service=files&t=e9490f6c90acf10854f77260a8d75287&download&path=/Documents/OPC%202014%20SMR%20slides%20v1.0%20WD%2028%20Jan%202014.pdf)                                                     | Albert Chen &                              
                                                                                                                                                                                                                                                            Jim Malina                                  | Jan 28, 2014     | Western Digital Corporation          | No                     |
| [Chassis Design Best Practices to Optimize Hard Drive I/O Performance](http://files.opencompute.org/oc/public.php?service=files&t=e9490f6c90acf10854f77260a8d75287&download&path=/Documents/OPC%202014%20SMR%20slides%20v1.0%20WD%2028%20Jan%202014.pdf) | Richard N Repp                             | May 8, 2014      | Seagate Technology                   | No                     |
| [Cloud Storage Challenges and Opportunities](http://files.opencompute.org/oc/index.php/apps/files/download/Shared/Storage/Presentations/UTSA%20May%202014/IO%20Switch%20Technologies%20%40%20OCP.pdf)                                                    | Dimitar Boyn                               | May 8, 2014      | ioSwitch                             | No                     |
| [SMR Zoned Block Device Overview](http://files.opencompute.org/oc/public.php?service=files&t=3963328530485f6e5944ba7ce4d1f8e3)                                                                                                                           | Timothy Feldman                            | July 21, 2014    | Seagate Technology                   | No                     |
| **OCP European Summit, Paris, October 30 & 31, 2014**                                                                                                                                                                                                    |                                            |                  |                                      |                        |
| [State of the Storage](http://files.opencompute.org/oc/public.php?service=files&t=af8b0d9cfeed644ea95b198a27445a3d)                                                                                                                                      | Asghar Riahi                               | October 30, 2014 | OCP Storage Committee Report         | No                     |
| [Which OCP Storage is right for you?](http://files.opencompute.org/oc/public.php?service=files&t=b3be524c3c7a7cd098ea66c2096a2f49)                                                                                                                       | Adam Tarnowski                             | October 30, 2014 | Hyve Solutions                       | No                     |
| [Object Drives - A New Architectural Positioning?](http://files.opencompute.org/oc/public.php?service=files&t=ff7d4cd7a591aef0e48f507f247d41f8)                                                                                                          | Mark Carlson                               | October 30, 2014 | Toshiba                              | No                     |
| [SMR Directions: Data Center Applications](http://files.opencompute.org/oc/public.php?service=files&t=47800d74214232d61b214dae63f1a3f7)                                                                                                                  | Jim Malina                                 | October 30, 2014 | Western Digital                      | No                     |
| [The Future of Cheap & Deep](http://files.opencompute.org/oc/public.php?service=files&t=8edaaf08ae20198be5a0c7fd72e00609)                                                                                                                                | Philippe Vaillant                          | October 30, 2014 | Seagate Technology                   | No                     |
| [SMR, the ZBC/ZAC Standards and the New libzbc Open Source Project](http://files.opencompute.org/oc/public.php?service=files&t=9898d025981776005afe4e3755c758ee)                                                                                         | Jorge Campello                             | October 30, 2014 | HGST                                 | No                     |
| [Capacity to Bigfoot Lead with Kinetic and Rausch](http://files.opencompute.org/oc/public.php?service=files&t=39854be9394ed271cc3cf135b54dfd38)                                                                                                          | Joe Fagan & Sebastian Noelting             | October 31, 2014 | Seagate Technology & Rausch          | No                     |
| **OCP Engineering Workshop San Jose, March 9, 2015**                                                                                                                                                                                                     |                                            |                  |                                      |                        |
| [State of The Storage](http://files.opencompute.org/oc/public.php?service=files&t=c12c0854bf6eb79af5c7ca843ddb6951)                                                                                                                                      | Asghar Riahi                               | March 9, 2015    | OCP Storage Chair/Seagate Technology | No                     |
| [Leveraging Ceph on Next Gen Storage](http://files.opencompute.org/oc/public.php?service=files&t=daacb981fdafb6edbb1dd1c8c62e5204)                                                                                                                       | Jamon Bowen                                | March 9, 2015    | Seagate Technology                   | No                     |
| [HatTrick High Density OCP Storage Solution](http://files.opencompute.org/oc/public.php?service=files&t=5057d6f51337cb471f13d968d15d3554)                                                                                                                | Howard Cohen                               | March 9, 2015    | StackVelocity                        | Yes                    |
| [Object Drives, A New Architectural Positioning?](http://files.opencompute.org/oc/public.php?service=files&t=20e078f4d5a55407fe429490e9769699)                                                                                                           | Mark Carlson                               | March 9, 2015    | SNIA/Toshiba                         | No                     |
| [Seagate Kinetic Open Storage Platform](http://files.opencompute.org/oc/public.php?service=files&t=2955fec0a0beae061c0c17e42dd4f717)                                                                                                                     | David Burks & Mayur Shetty                 | March 9, 2015    | Seagate Technology                   | No                     |
| [Architecting Highly Efficient Web-scale Cold Storage for Unstructured Data](http://files.opencompute.org/oc/public.php?service=files&t=09f44e3505ba066d835ec93355c80a71)                                                                                | Mark Goros & Jie Yu                        | March 9, 2015    | Caringo / WD                         | No                     |
| [Storage & Certification Joint Session](http://files.opencompute.org/oc/public.php?service=files&t=e9750c0e9481bb822f1b8d1772b79f9c)                                                                                                                     | Asghar Riahi & Thao Nguyen & YF & Paul Rad | March 9, 2015    | Seagate,Facebook, ITRI, UTSA         | No                     |
| [Evolving from Appliance Switched Fabrics to Device Switched Fabrics](http://files.opencompute.org/oc/public.php?service=files&t=2dedcbf758cde29fde47249a616122db)                                                                                       | Dimitar Boyn                               | March 9, 2015    | ioSwitch                             | No                     |
| [SMR Directions: Data Center Applications](http://files.opencompute.org/oc/public.php?service=files&t=0cc61526c49461d094b12642f06c540c)                                                                                                                  | Jim Malina & Albert Chen                   | March 9, 2015    | WD                                   | No                     |
| **OCP Summit San Jose, March 10, 2015**                                                                                                                                                                                                                  |                                            |                  |                                      |                        |
| [Health monitoring & predictive analytics](http://files.opencompute.org/oc/public.php?service=files&t=9225f0b423f3256f81c7ce9438bed423)                                                                                                                  | Christian B. Madsen & Andrei Khurshudov    | March 10, 2015   | Seagate Technology                   | No                     |
| [Honey Badger and Panther+](http://files.opencompute.org/oc/public.php?service=files&t=d304d7107b03b47fbad9c6449cdda486)                                                                                                                                 | Mike Yan                                   | March 10, 2015   | Facebook                             | Yes                    |
| [S5,the ALL-FLASH Software Defined Storage for CLOUD](http://files.opencompute.org/oc/public.php?service=files&t=dbefcf30a94ed126052081341e2ce11b)                                                                                                       | Vince Zhou                                 | March 10, 2015   | NetBRIC Technology                   | Yes                    |
| [“Igloo” Cold Storage Concept](http://files.opencompute.org/oc/public.php?service=files&t=17b7dc4847f863416a36fff9cf4bf3f1)                                                                                                                              | Rob Ryan                                   | March 10, 2015   | WD Labs                              | No                     |
| **OCP Summit San Jose, March 11, 2015**                                                                                                                                                                                                                  |                                            |                  |                                      |                        |
| [SMR, The Future of Cheap and Deep](http://files.opencompute.org/oc/public.php?service=files&t=d93085e373c238a3a47218040ad38c67)                                                                                                                         | Paul Renden                                | March 11, 2015   | Seagate Technology                   | No                     |
| [Optimal Methods for Handling Our Precious Data](http://files.opencompute.org/oc/public.php?service=files&t=94983d8340ed475e9e7f27d9884affba)                                                                                                            | Amit Chattopadhyay                         | March 11, 2015   | WD                                   | No                     |
|                                                                                                                                                                                                                                                          |                                            |                  |                                      |                        |

#### Storage Committee Review

This section contains all the documents currently under review by the Storage Committee.

| Specification                                                                                                                                                | Version | Submit Date   | Contributor | Notes                                |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------|---------|---------------|-------------|--------------------------------------|
| [Seagate Nytro™ XP6209 Application Acceleration Card](http://files.opencompute.org/oc/public.php?service=files&t=70cade8777bee41f57ffc3a1af72fe69)           | v2      | Jan 24, 2014  | Seagate     | Currently under the community review |
| [LSI Open Vault Storage Hardware V0.85 OR-draco-bueana-0.85](http://files.opencompute.org/oc/public.php?service=files&t=e6e5dbbdb706685960dddd7e4b56473d)    | v0.85   | Jan 24, 2014  | Avago       | Currently under the community review |
| [OCP C&I Storage Certification Specification and Test Plan](http://files.opencompute.org/oc/public.php?service=files&t=35d787b63af6b5f2c9da9a0e0faebcd3)     | v0.14   | Nov 5, 2014   | OCP C&I     | Currently under the community review |
| [Honey Badger Electrical Files](http://files.opencompute.org/oc/public.php?service=files&t=a4b50a9f6f166d21b9f4e032deb6b65d)                                 | \-      | Mar 5, 2015   | Wiwynn      | Currently under the community review |
| [Honey Badger Mechanical Files](http://files.opencompute.org/oc/public.php?service=files&t=a813f120d5e7e512000bb5deff4b0ed9)                                 | \-      | Mar 5, 2015   | Wiwynn      | Currently under the community review |

### IC Review

This section contains all the document currently approved by the Storage committee and sent to Incubation Committee for their review.

| Specification                                                                                                                                                | Version | Submit Date   | Contributor        | Notes                         |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------|---------|---------------|--------------------|-------------------------------|
| [Open_Compute_Project_Honey_Badger_Specification_v0.8_for_IC](http://files.opencompute.org/oc/public.php?service=files&t=5dc72e32ba081baf0a8a99b46183888c)   | v0.8    | Jan. 8, 2015  | Facebook           | Currently under the IC review |
|                                                                                                                                                              |         |               |                    |                               |
| [Open_Compute_Project_Panther+\_Specification_v0.8_for_IC](http://files.opencompute.org/oc/public.php?service=files&t=673076c4f2582a5c13825295709c5b07)      | v0.8    | Jan. 8, 2015  | Facebook           | Currently under the IC review |
| [Honeybadger_userver_pvt_sch_v03_20150120_OCP](http://files.opencompute.org/oc/public.php?service=files&t=2323efc122194a4582b88a4608498edb)                  | v1B     | Jan. 20, 2015 | Wiwynn             | Currently under the IC review |
| [HONEYBADGER_BASEBOARD_LSI_PVT_SCH_V01_20141117_OCP](http://files.opencompute.org/oc/public.php?service=files&t=601038a4e4233a419075a2c55379e640)            | v1B     | Jan. 20, 2015 | Wiwynn             | Currently under the IC review |
| [MF1_V03-001_2015_01_22_2030](http://files.opencompute.org/oc/public.php?service=files&t=6141d850e687bb263d4926a1cf461272)                                   | v0.51   | Jan. 22, 2015 | Quanta             | Currently under the IC review |
| [Requirements agreed with ODMs](http://files.opencompute.org/oc/public.php?service=files&t=90d8e7d81f7a82ca5cc79fe233750e4c)                                 | N/A     | Jan. 20, 2015 | Facebook           | Currently under the IC review |

### Accepted Projects

| Specification                                                                                                                                                | Version | Submit Date   | Contributor        | Notes                         |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------|---------|---------------|--------------------|-------------------------------|
| [Storage device with Ethernet Interface](http://files.opencompute.org/oc/public.php?service=files&t=3f4d2fedf373ae0b29a2b86f0255da1b)                        | v 4     | Nov 6, 2014   | Seagate Technology |                               |
| [Single port T-Card for storage device with Ethernet interface](http://files.opencompute.org/oc/public.php?service=files&t=5d97db55d56a240527271a6ae5094cbb) | v 2     | Aug 21, 2014  | Seagate Technology |                               |
| [Example of Open Storage Ethernet Device Implementation](http://files.opencompute.org/oc/public.php?service=files&t=9b396f68a4c2ca4e33d01fd6009cc367)        | v 3     | Aug 20, 2014  | Seagate Technology |                               |
| [Single_Port_T-Card_files](http://files.opencompute.org/oc/public.php?service=files&t=ecbb012548799414f1ea0794476c50ff)                                      | v 1     | Jan 13, 2014  | Seagate Technology |                               |
| [Decathlete Server Board Standard v1 (PDF)](http://files.opencompute.org/oc/public.php?service=files&t=6f093f48a77d948ea2a96b778f932c35)                     | v2.0    | May 31, 2013  | Intel              | Version Independent           |
| [Open Vault Storage Hardware V0.8 OR-draco-bueana-0.8 (PDF)](http://files.opencompute.org/oc/public.php?service=files&t=94978d74f940986f99e4282a424ad08f)    | v0.8    | Apr 16, 2014  | Facebook           |                               |
| [Cold Storage Hardware v0.7 ST-draco-abraxas-0.7 (PDF)](http://files.opencompute.org/oc/public.php?service=files&t=fe369c02b049394b5d94b44e084aceb6)         | v0.7    | Apr 16, 2014  | Facebook           |                               |