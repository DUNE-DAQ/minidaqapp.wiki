18-Feb-2021, KAB: starting notes on developments that we need to coordinate as we approach the dunedaq-v2.3.0 and v2.4.0 releases.

### Changes that are local to a small number of repositories

* moving the raw data decoders to the correct repo

### Changes that are fairly global, don't need to be coordinated, and *aren't* waiting on anything

* improving the handling of errors (exceptions, ERS messages)

### Changes that are fairly global, don't need to be coordinated, and *are* waiting on something

* converting to the use of the _logging_ package [waiting on `TLOG() << ers::Issue` investigation)
* adding the use of the operational monitoring (opmon) package [waiting on daq-cmake change and opmon availability]

### Changes that are fairly global and need to be coordinated

* Style Guide change - remove the "m_" prefix from struct field names
* Timestamp changes
   * convert the readout window times to absolute values (detector time)
   * adding an "offset" field so that trigger_time, readout_window_start, and readout_window_end can be converted to reasonable wall clock times in test environments