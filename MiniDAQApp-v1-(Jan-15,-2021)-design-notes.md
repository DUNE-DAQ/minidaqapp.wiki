# Introduction

The MiniDAQApp v1 demonstrates the following, within a single application using the DUNE DAQ application framework:
* creation and distribution of trigger decisions to frontend readout modules
* creation of data fragments in response to trigger decisions (from fake FELIX TPC data)
* building of events from multiple data fragments
* writing of events to disk in HDF5 format

Some of the many things that are not included in this version of the application are:
* readout of a real FELIX card
* any interprocess communication
* much error handling
* interface with data selection system

# Modules and queues

The organization of MiniDAQApp v1 in terms of app framework modules and queues is shown in the diagram below:

![](https://user-images.githubusercontent.com/36311946/104197413-9dcf6700-53ea-11eb-84be-faec37d60fd9.png)

## Data flow modules

### `RequestGenerator`

### `FragmentReceiver`

### `DataWriter`

## Readout modules

### `FakeCardSource`

### `DataLinkHandler`

## Miscellaneous modules

### [`TriggerDecisionEmulator`](https://github.com/DUNE-DAQ/trigemu/tree/develop/plugins)

`TriggerDecisionEmulator` (TDE) creates trigger decisions and sends them to the dataflow subsystem. In this respect, it is effectively a fake Module-Level Trigger. TDE generates triggers at fixed timestamp intervals, controlled by configuration. Each trigger decision requests data for a random window of time, and from a random number of links. The random values are between limits set by configuration - the lower and upper bounds may be set equal to effectively remove the randomness. The full set of configuration parameters can be seen in [the `TriggerDecisionEmulator` schema](https://github.com/DUNE-DAQ/trigemu/blob/develop/schema/trigemu-TriggerDecisionEmulator-schema.jsonnet).

The `TimeSync` message queue needs some explanation: TDE must generate trigger decisions with timestamps that are likely to be present in the data in the frontend buffers - that is, timestamps that are close to "now". In the full system with a real data selection system, this happens automatically, since the trigger decisions are generated based on the data coming from the frontend, but in the MiniDAQApp v1, we have to fake it. We do this by having the `DataLinkHandler` modules periodically send the timestamp of the newest item in their buffers to the TDE, allowing it to estimate the "current" timestamp.
