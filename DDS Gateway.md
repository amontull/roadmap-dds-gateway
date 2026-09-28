
# DDS Gateway Concept

## Table of Contents

- [Motivation](#motivation-and-overview)
- [References](#references)
- [Use cases](#use-cases)
- [Technical Concept](#technical-concept)
    - [Deployment View](#deployment-view)
    - [Data Model](#data-model)
    - [Dynamic View](#dynamic-view)
    - [Safety Aspects](#safety-aspects)
    - [Security Aspects](#security-aspects)
    - [Integration Details](#integration-details)
- [Validation Criteria](#validation-criteria)
- [Constraints to/from other features](#constraints-tofrom-other-features)

## Motivation and Overview

The motivation behind the DDS Gateway is to bridge the communication gap between legacy CAN-based ECUs and modern central compute units using DDS.
AUTOSAR supports routing of CAN messages to Ethernet through the PduR module, however signals need to be translated into a format compatible with DDS, which is where the DDS Gateway comes into play.


## References

- [RTI Connext Micro AUTOSAR architecture example](https://community.rti.com/static/documentation/connext-micro/current/doc/html/appendices/autosar_architecture.html): example DdsCdd runnables, scheduling, and TcpIp integration; not a universal COM-to-DDS timing guarantee.
- [RTI AUTOSAR Runtime CDD Code Generator features](https://community.rti.com/static/documentation/connext-drive/3.1.1/doc/manuals/connext_drive/integration_toolkit_for_autosar_classic/rti_cdd_code_generator/features.html): supported Classic types and generated RTE-to-DDS conversions; documents fixed-size arrays and discriminated unions, not the proposed variable-length sequence.

## Use cases

- **[UC_1] Gateway runs in an Autosar Classic, Connext Micro setup (DdsCdd)**

    Reference architecture for developing this concept is based on the assumption that
    this Gateway will run on top of an Autosar COM stack and Connext Micro implementations.

- **[UC_2] DDS Gateway supports deployment at Zonal controller side**

    Design supports the deployment at the Zonal controller side, assuming that this Gateway is meant to route CAN messages from/to Legacy ECU's to/from DDS messages to the Central Compute Unit, from within the Zonal Controller.

    *(Legacy ECU) CAN ---> (Zonal Controller) CAN2DDS ---> (Central Compute) DDS*

- **[UC_3] DDS Gateway supports deployment at Central Compute side**

    Customers might decide to use the Routing capabilities of PduR module to route CAN messages to the Ethernet on the Zonal controller side. However the DDS Gateway would still be necessary to translate those signal based Ethernet messages into DDS-compatible formats at the Destination.

    *(Legacy ECU) CAN ---> (Zonal Controller) CAN2ETH PduRouting ---> (Central Compute) ETH2DDS*

- **[UC_4] Gateway on Zonal controller assumes certain End-2-End latency**
    
    Certain latency from TX frame on `Legacy ECU` to RX frame on `Central Compute`is assumed.
    Fast forward all traffic would lead to CPU ISR runtime overhead on Zonal Controller side.

- **[UC_5] Gateway supports all Signal based traffic classes**

    Cyclic, Event, Request-Response, E2E, Multiplexed and Signal-Grouped messages shall be supported by a cohesive data model.

- **[UC_6] Gateway optimizes Bandwidth and Resources utilization**

    Data model shall be designed with Bandwidth and resources utilization in mind.

    *(Otherwise why not just route the CAN messages directly to the Ethernet without any optimization - PduR would do that out of the box)*
    
- **[UC_7] Seamless generation out of Autosar Arxml models and formats**


## Technical Concept


### Deployment View

#### UC_2: Gateway at Zonal Controller

Gateway is deployed in the AUTOSAR Classic Zonal Controller, forwarding COM signals to Central Compute as DDS samples and translating DDS data back to CAN.

![UC_2 deployment view: gateway at Zonal Controller](out/deployment-view.svg)

[PlantUML source](design/deployment-view.puml)

#### UC_3: Gateway at Central Compute

CAN data is routed to Ethernet from the Zonal Controller using PduR mechanisms. It is then sent to a gateway at Central Compute, where it is translated to DDS.

![UC_3 deployment view: gateway at Central Compute](out/deployment-view-uc3-central-compute.svg)

[PlantUML source](design/deployment-view-uc3-central-compute.puml)

### Data Model

The goal of the Gateway data model is to efficiently map CAN signals to DDS samples while preserving signal identities and their association with the original CAN messages.

The payload versus overhead trade-off is considered in the design, ensuring efficient use of bandwidth while maintaining signal traceability.


![Data model](out/data-model.svg)

[PlantUML source](design/data-model.puml)

> **Note: Autosar approach**
>
> AUTOSAR COM stacks provide direct access to individual signals regardless of their grouping in CAN messages.
> Same applies to Application SW-C's accessing signals via AUTOSAR COM.
> For this reason, the data model allows grouping of multiple signals of different CAN messages into a single DDS sample, while still preserving individual signal identities and their association with the original CAN messages.

### Runtime View

DdsCdd is intended to run periodically on a fast task alongside TcpIp; 5 ms is an example period to validate against the end-to-end latency budget. At each cycle, it collects COM signals marked `IsUpdated=true` and appends them to the shared topic's signal sequence.

DDS sample fragmentation is not allowed. If pending data exceeds the configured 64 KiB sample cap, the gateway publishes multiple DDS samples, splitting only between complete CAN messages so signals from the same message remain together (timing consistency).

![Runtime view](out/runtime-view.svg)

[PlantUML source](design/runtime-view.puml)


### Safety Aspects

For E2E-protected CAN messages, the Zonal Controller and DDS Gateway act as a **black channel**: they forward the COM signals belonging to the message, including its E2E counter and CRC, without checking, recalculating, or changing the protected content. The originating ECU produces the protection data; the central compute endpoint reconstructs the protected representation and performs E2E validation. The same principle applies in the reverse direction when central compute is the producer.

Packing into DDS must preserve each protected message's boundary, signal identity, exact protected values, and sequence, even when one DDS sample contains signals from several CAN messages. Protected updates must not be silently dropped, merged, or reordered. Whether COM exposes everything needed to reconstruct the protected byte representation at the destination is a design constraint to verify; a signal ID and CAN message ID alone may not distinguish repeated occurrences of the same message.

![E2E black-channel forwarding](out/safety-aspects.svg)

[PlantUML source](design/safety-aspects.puml)

### Security Aspects

TBD

### Integration Details

TBD

Tooling... dependencies... limitations... 


## Validation Criteria

TBD


## Constraints to/from other features

TBD
