Working area based on instructions here:

https://github.com/DUNE-DAQ/minidaqapp/wiki/Simple-instructions-for-running-the-app

And readout package based on instructions here:

https://github.com/DUNE-DAQ/readout/blob/master/README.md

The exact commit hashes and branches of everything in my working area are:

```
./minidaqapp    adf8bba     feature/add-config-with-readout-timesyncs
./trigemu       fab62e7     main                                   
./dfmodules     5c78443     main                                   
./readout       8b91b67     master                                 
./filecmd       223b0de     master                                 
./appfwk        465e33d     develop                                
./dfmessages    b68cdee     main                                   
./daq-cmake     c055599     develop                                
./dataformats   2bd9175     main    (tag:snapshot_before_changes_06Jan2021)
```

`minidaqapp/schema/slightlyreal-minidaq-app-readout-timesyncs.jsonnet` is like `slightlyreal-minidaq-app.jsonnet` but the readout modules `DataLinkHandler` and `FakeCardReader` are included, and `FakeTimeSyncSource` is removed. `TimeSync` messages are sent from the `DataLinkHandler` to `TriggerDecisionEmulator` (instead of from `FakeTimeSyncSource` as before). The `FakeDataProd` modules remain, and are connected to the fragment receiver. The `DataLinkHandler`'s data output is not connected to anything.

I can run `slightlyreal-minidaq-app-readout-timesyncs.json` "successfully" in that it doesn't crash, doesn't print lots of errors (although there are some), and a non-empty HDF5 file is created at the end.