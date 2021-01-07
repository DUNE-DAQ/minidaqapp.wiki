Working area based on instructions here:

https://github.com/DUNE-DAQ/minidaqapp/wiki/Simple-instructions-for-running-the-app

And readout package based on instructions here:

https://github.com/DUNE-DAQ/readout/blob/master/README.md

The exact commit hashes and branches of everything in my working area are:

```
./minidaqapp    467f2ea     feature/add-config-with-readout-fragments
./trigemu       fab62e7     main                                   
./dfmodules     5c78443     main                                   
./readout       3860dfe     master                                 
./filecmd       223b0de     master                                 
./appfwk        465e33d     develop                                
./dfmessages    b68cdee     main                                   
./daq-cmake     c055599     develop                                
./dataformats   2bd9175     (tag:snapshot_before_changes_06Jan2021)
```

`src/ReadoutModel.hpp:67` is modified to read `fake_trigger_ = false;`

`minidaqapp/schema/slightlyreal-minidaq-app-readout-timesyncs.jsonnet` is like `slightlyreal-minidaq-app.jsonnet` but the readout modules `DataLinkHandler` and `FakeCardReader` are included, and `FakeTimeSyncSource` is removed. `TimeSync` messages are sent from the `DataLinkHandler` to `TriggerDecisionEmulator` (instead of from `FakeTimeSyncSource` as before). The `FakeDataProd` modules remain, and are connected to the fragment receiver. The `DataLinkHandler`'s data output is not connected to anything.

I can run `slightlyreal-minidaq-app-readout-timesyncs.json` "successfully" in that it doesn't crash, doesn't print lots of errors (although there are some), and a non-empty HDF5 file is created at the end.

The latest item is `slightlyreal-minidaq-app-readout-fragments.json(net)` which removes the `FakeDataProd`s and connects the `DataLinkHandler`s up to the request and fragment response queues. Currently there is just one link, and `daq_application` crashes when I run with this config. I suspect memory corruption.