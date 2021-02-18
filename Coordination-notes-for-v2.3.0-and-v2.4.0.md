18-Feb-2021, KAB: notes on developments that need to be coordinated as we approach the dunedaq-v2.3.0 and v2.4.0 releases.

1. Changes that are local to a small number of repositories

   1. moving the raw data decoders to the correct repo

1. Changes that are fairly global, don't need to be coordinated, and *aren't* waiting on anything

   1. improving the handling of errors (exceptions, ERS messages)

1. Changes that are fairly global, don't need to be coordinated, and *are* waiting on something

   1. converting to the use of the _logging_ package [waiting on `TLOG() << ers::Issue` investigation)
   1. adding the use of the operational monitoring (_opmon_) package [waiting on _daq-cmake_ change and _opmon_ availability]

1. Changes that are fairly global and need to be coordinated

   1. Style Guide change - remove the "m_" prefix from struct field names
   1. Timestamp changes
      1. convert the readout window times to absolute values (detector time)
      1. adding an "offset" field so that trigger_time, readout_window_start, and readout_window_end can be converted to reasonable wall clock times in test environments