---
download: true
layout: download-details
title: Simu5G
logo: /images/logo/simu5g.png
logo-tooltip: Simu5G is a simulator for 5G NewRadio and LTE/LTE-A networks for OMNeT++ and INET frameworks.
sortkey: "02"
category: models
tags: featured model framework inet4 omnetpp6 omnetpp5
keywords: 3gpp, wireless, cellular, 5g, nr, lte, epc, 5gc, qos, mec, d2d, voip, emulation
github-url: https://github.com/Unipisa/Simu5G
website-url: https://simu5g.org
opp-env-command: opp_env install simu5g-latest
---

Simu5G is a simulator for 5G NewRadio and LTE/LTE-A networks for OMNeT++ and INET frameworks.
It is meant for end-to-end, system-level performance evaluation: its base stations, UEs and
core network nodes work together with INET's hosts, routers and applications in the same network.

Simu5G models the full LTE and NR user-plane protocol stack (SDAP, PDCP, RLC, MAC, PHY), with
RLC per TS 38.322 and TS 36.322, data radio bearers and QoS flows, QoS-aware scheduling, and an
EPC or 5G core with GTP-U tunneling. UEs can have IPv4, IPv6, IPv4v6, Ethernet or Unstructured
PDU sessions. Control-plane procedures such as attach, session establishment, handover and radio
link failure are modeled between modules that correspond to the 3GPP entities, through direct
calls instead of simulated signaling.

On the radio side, Simu5G supports FDD and TDD, multiple numerologies, carrier aggregation,
5G standalone, EN-DC and NE-DC deployments, X2-based handover and coordinated scheduling, and a
stochastic channel model per 3GPP TR 36.814, TR 36.873 and TR 38.901, with background cells and
UEs for large-scale scenarios. Further features are device-to-device communications, an
ETSI-compliant model of Multi-access Edge Computing (MEC), vehicular mobility through Veins, and
real-time network emulation.

Simu5G is the result of a joint research project carried out by Intel Corporation and
the Computer Networking Group of the University of Pisa, Italy, building on SimuLTE.
Since version 1.3.1, it has been developed by the OMNeT++ Core Team, in coordination with
the University of Pisa.
