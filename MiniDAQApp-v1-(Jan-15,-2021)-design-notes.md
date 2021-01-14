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

## `TriggerDecisionEmulator`

