04-Jun-2021, KAB:  On this page, I'm listing topics that I believe need discussed as part of the planning for work to do in v2.8.  I've attempted to categorize the, and they have to do with topics that are relevant for the Dataflow subsystem and the overall MiniDAQ system.

### Category: discussions of internal Dataflow implementation details

1. how we specify HDF5 formatting parameters

### Category: MiniDAQ system topics

### Category: cross-working group topics

### Category: Discussion with Offline

Alessandro and Kurt need to get together to work on initial documentation that we can use in the discussion with offline folks.
* proposed meeting times:  TBD
* topics: shared code, data formats, and evolution of both


***

    I would like to have an internal (DAQ) discussion about how we specify HDF5 formatting parameters
    I need to write up the notes from our discussion of TriggerRecords and TimeSlices from a few weeks ago and socialize that with DAQ folks
    Dataflow and UDAQ folks need to talk about SNB readout
    ditto the TP stream
    Giovanna mentioned the desire to discuss request/reply messaging
    Brett asked about driving the optional inputs of confgen scripts with a configuration file, and it would be good to talk about that possibility
    Dataflow and DataSelection should talk about GeoID values to use for Trigger fragments
    DF, DS, and others should talk about serialization of Trigger data into fragments
    leftover topics from v2.6.0:
        timestamp synchronization between emulators of different detector types (e.g. TPC and PDS)?
        Python Style Guide?
        change the order of delivery of the Stop command to processes and/or modules?
        Phil's integration test framework?
        disable the TimeSync queues in the Readout apps when using the real HSI
        integration of the Timing app into the MiniDAQ system?
        a few more are on this project board
