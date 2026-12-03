
# DDS Gateway Concept

## Table of Contents

- [Motivation and Overview](#motivation-and-overview)
- [References](#references)
- [Use cases](#use-cases)
- [Technical Concept](#technical-concept)
    - [Deployment View](#deployment-view)
    - [Data Model](#data-model)
        - [Structural Data Model](#structural-data-model)
            - [Option 1: Signal Instances](#option-1-signal-instances)
            - [Option 2: Signal aggregation](#option-2-signal-aggregation)
        - [Behavioural Data Model](#behavioural-data-model)
            - [E2E protection](#e2e-protection)
            - [Priority handling: CAN arbitration to Ethernet TSN](#priority-handling-can-arbitration-to-ethernet-tsn)
    - [Runtime View](#runtime-view)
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

- **[UC_1] Gateway runs in an Autosar Classic, Connext Micro 4 setup (DdsCdd)**

    Reference architecture for developing this concept is based on the assumption that
    this Gateway will run on top of an Autosar COM stack and Connext Micro implementations.

- **[UC_2] DDS Gateway supports deployment at Zonal controller side**

    Design supports the deployment at the Zonal controller side, assuming that this Gateway is meant to route CAN messages from/to Legacy ECU's to/from DDS messages to the Central Compute Unit, from within the Zonal Controller.
    *(Legacy ECU) CAN ---> (Zonal Controller) CAN2DDS ---> (Central Compute) DDS*


- **[UC_3] Gateway on Zonal controller assumes certain End-2-End latency**
    
    Certain latency from TX frame on `Legacy ECU` to RX frame on `Central Compute`is assumed.
    Fast forward all traffic would lead to CPU ISR runtime overhead on Zonal Controller side.

- **[UC_4] Gateway supports all Signal based traffic classes**

    Cyclic, Event, Request-Response, E2E, Multiplexed and Signal-Grouped messages shall be supported by a cohesive data model.

- **[UC_5] Gateway optimizes Bandwidth and Resources utilization**

    Data model shall be designed with Bandwidth and resources utilization in mind.
    *(Otherwise why not just route the CAN messages directly to the Ethernet without any optimization - PduR would do that out of the box)*

- **[UC_6] Seamless generation out of Autosar Arxml models and formats**


## Technical Concept


### Deployment View

Gateway is deployed in the AUTOSAR Classic Zonal Controller, forwarding COM signals to Central Compute as DDS samples and translating DDS data back to CAN.

![UC_2 deployment view: gateway at Zonal Controller](out/deployment-view.svg)

[PlantUML source](design/deployment-view.puml)

### Data Model

#### Structural Data Model

The goal of the Gateway data model is to efficiently map CAN signals to DDS samples while preserving signal identities and their association with the original CAN messages.

The payload versus overhead trade-off is considered in the design, ensuring efficient use of bandwidth while maintaining signal traceability.

> **Note: Weak vs Strong typing**
>
> It is important to mention, that in both approaches mentioned in this document 
> it is possible to use either **strong** typing mechanisms, or **weak** typing.
>
> Both approaches have their own strengths and weaknesses that have been already 
> described in this [document](https://docs.google.com/spreadsheets/d/19daU6faYGmnw_fMN_7jhoCiIzFWhElk9toOv48oExh8/edit?gid=0#gid=0) 
> , so their discussion is not in the focus of this document. 

##### Option 1: Signal Instances

Given a predefined set of QoS patterns, we can define a one-to-one mapping between CAN signals and DDS instances.\
All signals matching a specific QoS pattern can use the corresponding DW/DR QoS profile.

This approach assumes batching is available; otherwise, the payload-to-overhead ratio would be too low for efficient bandwidth utilization.

This approach could also define one basic topic of each basic type, and use the ``signal_id`` as the key to identify each of the instances.

In addition to this, also, for similar signals (such as data from multiple position sensors), this approach can also use additional keys in the data types to improve resource usage. \
For example by adding an ``<optional> sensor_id`` key in the topic.


![Data model](out/data-model-single.svg)

| Pros | Cons |
| --- | --- |
| Easy to get started with, making it suitable for initial prototyping. | Visualization and debugging are less convenient (no system semantics). |
| Lower memory consumption, specially when using Weak Types. | Batching is required in Micro. |
| System agnostic | Timing inconsistencies can occur when signals that arrived in the same period are split across different batches. |
| | Bad bandwidth utilization depending on setup |


##### Option 2: Signal aggregation

This approach combines multiple signals into the same topic, regardless of whether they belong to different messages.

Signals can be grouped based on:
- Similarity of QoS patterns (data behaviour), or/and
- The model semantics expected by the System Designer (Central Compute friendly).

The DDS DataWriter and DataReader are configured with a predefined QoS profile for the aggregated topic.

Note that if **strong typing** is used, in this approach we loose the capability of keying the instances by ``signal_id`` or ``sensor_id``.
However, the system description semantics and flexibility are much improved.

![Data model](out/data-model-aggregation-strong.svg)

On the other side, when **weak typing** is used, keys can be used again, but the sample contains a sequence of generic signal entries rather than semantic data groups.\
Also, unbounded sequence support and weak typing mechanisms depend on the target integration.

![Data model](out/data-model-aggregation-weak.svg)


> **Note: Autosar approach**
>
> AUTOSAR COM stacks provide direct access to individual signals regardless of their grouping in CAN messages.
> Same applies to Application SW-C's accessing signals via AUTOSAR COM.
> For this reason, the data model allows grouping of multiple signals of different CAN messages into a single DDS sample, while still preserving individual signal identities and their association with the original CAN messages.


| Pros | Cons |
| --- | --- |
| Model semantics aligned with the system architecture. | Extra initial design efforts |
| Better bandwidth utilization without batching. | Requires a custom signal-to-topic mapping in the DdsCdd_Gateway. |
| Timing coherence between signals, which can be bundled together in the same instance. | More resource intensive (more instances) |



#### Behavioural Data Model

One of the most important benefits of migrating from signal based communication to a data-centric design, is the capabality of modelling 
the behaviour of your data, decoupled from your application development.

Here you will find an example proposal of different QoS settings depending on different CAN communication patterns.

**Example mappings only.** To be adapted each use case's loss tolerance, freshness budget and available resources. 


| CAN traffic pattern | `reliability.kind` | `history.kind`, `depth` | `deadline.period` | `durability.kind` | `liveliness.kind` | `time_based_filter.minimum_separation` | `lifespan.duration` | `ownership.kind` |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Cyclic state (temperature) | `BEST_EFFORT_RELIABILITY_QOS` | `KEEP_LAST_HISTORY_QOS`, 1 | Period + jitter | `VOLATILE_DURABILITY_QOS` | `AUTOMATIC_LIVELINESS_QOS` | 0; increase if decimation is allowed | State validity window | `SHARED_OWNERSHIP_QOS` |
| On-change state (current mode) | `RELIABLE_RELIABILITY_QOS` | `KEEP_LAST_HISTORY_QOS`, 1 | Infinite | `TRANSIENT_LOCAL_DURABILITY_QOS` for late joiners | `AUTOMATIC_LIVELINESS_QOS` | 0 | Infinite if valid until changed | `SHARED_OWNERSHIP_QOS` |
| Discrete event (button press) | `RELIABLE_RELIABILITY_QOS` | `KEEP_LAST_HISTORY_QOS`, N | Infinite | `VOLATILE_DURABILITY_QOS` | `AUTOMATIC_LIVELINESS_QOS` | 0 | Finite or Infinite (depending on function) | `SHARED_OWNERSHIP_QOS` |
| On-change state with cyclic refresh | `BEST_EFFORT_RELIABILITY_QOS` if the next refresh suffices; otherwise `RELIABLE_RELIABILITY_QOS` | `KEEP_LAST_HISTORY_QOS`, 1 | Max refresh interval + jitter | `VOLATILE_DURABILITY_QOS` | `AUTOMATIC_LIVELINESS_QOS` | 0 | State validity window | `SHARED_OWNERSHIP_QOS` |
| Request/reply (parameter read) | `RELIABLE_RELIABILITY_QOS` | `KEEP_LAST_HISTORY_QOS`, N | Infinite | `VOLATILE_DURABILITY_QOS` | `AUTOMATIC_LIVELINESS_QOS` | 0 | Remaining transaction validity | `SHARED_OWNERSHIP_QOS` |

> **Warning**
>
> Note that in Connext Micro, ``lifespan`` and ``time_based_filter`` QoS settings are not currently supported yet.

##### E2E protection

There are 2 main strategies that can be followed when mapping the behaviour of Signal based E2E protection to DDS traffic.

The approach taken is an independent decision: a cyclic or event-driven group can use either strategy below.

| Strategy | Zonal gateway | Central compute and safety trade-off |
| --- | --- | --- |
| **E2E tunneling (black channel)** | Pack the original protected group, CRC and sequence counter into DDS unchanged. Preserve each occurrence; do not coalesce it with a later update. | The HPC safety island verifies the original AUTOSAR E2E profile. The forwarding path may remain QM if justified by the safety case, reducing zonal qualification effort. DDS Deadline and Liveliness are health monitors, not E2E checks. |
| **Protocol translation** | Validate the CAN E2E header before removing it, convert the value to physical units (e.g., `float32` rad/s), then apply a new safety E2E DDS Profile snippet. | The Connext instance in the Central Compute side will veryfit and detect any integrity or freshness errors associated to the exchanged data. a sensor-independent interface. The gateway now has allocated ASIL responsibilities. RTI Connext Cert and the use of a separate Participant (with enabled CRC) is needed |

For more details on both options, see [Safety Aspects](#safety-aspects).

##### Priority handling: CAN arbitration to Ethernet TSN

For standard CAN data frames contending at the same time, `0x050` wins arbitration over `0x400`. DDS over UDP/IP does not inherit that ordering. Group DataWriters by priority band using distinct Publishers or transport instances; separate Publishers alone do not isolate queues.

Map the DDS [`TransportPriority` hint](https://community.rti.com/static/documentation/connext-micro/current/doc/html/programmersguide/transport_priority.html) to IP DSCP where supported, then configure the NIC and switches to map traffic to VLAN PCP and egress queues. **Example bands:** PCP 6/7 for safety/control, 4/5 for events/state, and 0/1 for diagnostics/logging. Reserve bands per vehicle network policy; time-scheduled control traffic also requires an IEEE 802.1Qbv gate schedule, not just a PCP marking.

### Runtime View

DdsCdd is intended to run periodically on a fast task alongside TcpIp; 5 ms is an example period to validate against the end-to-end latency budget. At each cycle, it collects COM signals marked `IsUpdated=true` and appends them to the shared topic's signal sequence.

DDS sample fragmentation is not allowed. If pending data exceeds the configured 64 KiB sample cap, the gateway publishes multiple DDS samples, splitting only between complete CAN messages so signals from the same message remain together (timing consistency).

![Runtime view](out/runtime-view.svg)


### Safety Aspects

The diagram below illustrates the **tunneling strategy** described in [Signal groups and E2E protection](#signal-groups-and-e2e-protection). The originating ECU produces the protection data; the central compute endpoint reconstructs the protected representation and performs E2E validation. The same principle applies in the reverse direction when central compute is the producer.

Packing into DDS must preserve each protected message's boundary, signal identity, exact protected values, and sequence, even when one DDS sample contains signals from several CAN messages. Protected updates must not be silently dropped, merged, or reordered. Whether COM exposes everything needed to reconstruct the protected byte representation at the destination is a design constraint to verify; a signal ID and CAN message ID alone may not distinguish repeated occurrences of the same message.

![E2E black-channel forwarding](out/safety-aspects-e2e-tunneling.svg)

The [protocol translation diagram](design/safety-aspects-protocol-translation.puml) shows the alternative: the gateway validates the original CAN E2E protection and publishes translated data through a separate CRC-enabled Connext Cert Participant. Its DDS QoS settings are examples, not a replacement for an application E2E profile or a safety case. **Internal only.**

![E2E black-channel forwarding](out/safety-aspects-protocol-translation.svg)

### Security Aspects

TBD

### Integration Details

TBD

Tooling... dependencies... limitations... 


## Validation Criteria

TBD


## Constraints to/from other features

TBD
