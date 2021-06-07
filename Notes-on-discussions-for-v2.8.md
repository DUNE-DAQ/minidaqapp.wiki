06-Jun-2021, KAB:  On this page, I'm listing topics that I believe need discussed as part of the planning for work to do in v2.8.  I've attempted to categorize them, and they have to do with topics that are relevant for the Dataflow subsystem (and its interfaces) and the overall MiniDAQ system.

I talked with Alessandro last week about how to schedule these discussions, and we agreed that I would make some proposals for specific times.  I haven't had time to lay out a full program of suggested times and topics, but in the absence of that, I'll propose that we start with the UDAQ and DF discussion of the storing of the TP stream on disk.  Please see below for my ideas on that discussion.

### Category: discussions of internal Dataflow implementation details

1. how we specify HDF5 formatting parameters

### Category: MiniDAQ system topics

1. Giovanna mentioned the desire to discuss request/reply messaging
1. Brett asked about driving the optional inputs of confgen scripts with a configuration file
1. timestamp synchronization between emulators of different detector types (e.g. TPC and PDS)?
1. Python Style Guide?
1. Phil's integration test framework?
1. disable the TimeSync queues in the Readout apps when using the real HSI
1. integration of the Timing app into the MiniDAQ system?
1. change the order of delivery of the Stop command to processes and/or modules?

### Category: cross-working group topics

1. I need to write up the notes from our discussion of TriggerRecords and TimeSlices from a few weeks ago and socialize that with DAQ folks.  This should probably start as a discussion between UDAQ and DF.
1. UDAQ and DF folks need to talk about the transfer of TP stream data from Readout Apps to DF App(s)
   * &#x1F53A;I'll propose&#x1F53A; that _we_ talk about this in the MiniDAQ Dev time slot on Tuesday or Wednesday this week, and follow it up with a discussion at the UDAQ or DF meetings (if needed).  The idea behind the initial, small group discussion is to come to a basic common understanding before presenting the topic in a forum that might invite lots of ideas.  I propose that the required attendees at the initial discussion are Roland & UDAQ developers and Kurt and DF developers.  Also, I propose that the members of the MiniDAQ dev team, Giovanna, and Alessandro have the opportunity to opt-in, either at the 'optional' or 'required' level.  'Required' attendees have the ability to influence when the discussion happens, of course.
1. We should also talk about the SNB readout (e.g. wait until after 2.8?)
1. Dataflow and DataSelection should talk about GeoID values to use for Trigger fragments
1. DF, DS, and others should talk about serialization of Trigger data into fragments

### Category: Discussion with Offline

Alessandro and Kurt need to get together to work on initial documentation that we can use in the discussion with offline folks.
* proposed meeting times:  TBD
* topics: shared code, data formats, and evolution of both
