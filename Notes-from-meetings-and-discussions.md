16-Dec-2020; Notes from MiniDAQApp discussion and DFWG meeting; Kurt's notes

Topics of discussion at the MiniDAQApp meeting:
1. starting to use the “MiniDAQApp” name - no objections
1. Style guide updates.  A general proposal was to import Google recommendations on variable names.  I'm not sure if that is consistent with the specific choices that we discussed, but here are the specific choices:
   1. local variables have lower-case letters and underscores ("my_value")
   1. class data members have lower-case letters, underscores, and a trailing underscore ("my_data_member_")
   1. static data members: capitals or "s_"?  I think that the consensus was all upper-case letters with underscores, but I could be wrong.
   1. typedefs: preference is for lower case letters, underscores, and a trailing "_t" ("my_favorite_type_t")
   1. class and structure names: mixed case, no underscores, with the first letter capitalized (e.g. "MyFavoriteClass")
   1. among the following options for method names, I believe that there was a slight preference for f+g.  (b+c was the runner-up).
      1. GetMyValue()
      1. getMyValue
      1. doSomething()
      1. myvalue() ; myvalue(int)
      1. my_value(); my_value(int)
      1. get_my_value()
      1. do_something()
1. Messages and data structures
   * Eric reported that he has updated variable names based on emails in recent days
   * the desired pattern is for the Fragment to have everything in contiguous memory
   * the TriggerRecord could/should support both models (scattered memory is fine, for now; serialized/contiguous can come later)
   * We talked about the use of typedefs for our DAQ raw data structures.  A consensus was not reached.
   * Component lists - we agreed that "actual" components can be determine from the data Fragments present in the TriggerRecord.  For the list of requested components that we store in the TriggerRecordHeader, it would be nice to use an old-school representation (i.e. not an std::vector) so that an extra serialization step will not be needed.
   * operator<< is desirable.  There was some discussion about whether this could/should include the raw data.  TBD.

daqrawdata
* both the existing decoders and the data structures that the DAQ adds/controls

dataformats  (daq-rawdata will become this)

We will put the common data structures in the existing repo that Roland mentioned


The “init” transition does not include module-specific configuration; just queues
ome possible topics of discussion that I have noted:
“MiniDAQApp” name
Style Guide updates (and corresponding code changes)
contents of the messages and data structures
configuration
updates from the sub-groups
data structures and messages
readout
dataflow
trigger decision emulator
updates to the diagrams (I’ll probably just talk with Giovanna offline)