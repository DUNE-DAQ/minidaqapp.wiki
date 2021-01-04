
### Steps as of 22-Dec-2020

1. create a new software area using the instructions for dunedaq-v2.0.0
1. add the following repositories to the /sourcecode area:
   * `git clone https://github.com/DUNE-DAQ/appfwk.git`
   * `git clone https://github.com/DUNE-DAQ/dataformats.git`
   * `git clone https://github.com/DUNE-DAQ/dfmessages.git`
   * `git clone https://github.com/DUNE-DAQ/dfmodules.git -b feature/EmulatedFragments`
   * `git clone https://github.com/DUNE-DAQ/trigemu.git`
   * `git clone https://github.com/DUNE-DAQ/minidaqapp.git`
1. add HighFive setup lines to your .dunedaq_area file:
    ```
    3d2
    <     "/cvmfs/dune.opensciencegrid.org/dunedaq/DUNE/products_dev" 
    23d21
    <     "highfive v2_2_2 e19:prof"
    ```
1. add the new repositories to the sourcecode/CMakeLists.txt file:
    ```
    24c24
    < set(build_order "daq-cmake" "logging" "cmdlib" "restcmd" "appfwk" "ipm" "driver" "udaq-readout" "dataformats" "dfmessages" "ddpdemo" "listrev" "trigemu" "dfmodules")
    ---
    > set(build_order "daq-cmake" "logging" "cmdlib" "restcmd" "appfwk" "ipm" "driver" "udaq-readout" "ddpdemo" "listrev")
    ```
1. `setup_build_environment`
1. `build_daq_software.sh --install`
1. `setup_runtime_environment`
1. `daq_application -c stdin://sourcecode/minidaqapp/test/slightlyreal-minidaq-app.json`

### Additional notes as of 02-Jan-2021

**Apologies:  the steps described below are not working as of 04-Jan-2021.  There is a problem with building and running one of the _dfmodules_ unit tests.  Hopefully, this will be resolved soon.**

* to pick up the latest code and configuration changes, including some initial _Inhibit_ generation and some writing of the data to an HDF5 file, update to the following code in your software area:
   * `cd sourcecode/dfmodules`
   * `git checkout feature/HDF5WriterConfig`
   * `cd ../minidaqapp`
   * `git checkout feature/WorkBranchForDFModulesChanges`
   * `cd ../..`
   * do a clean rebuild
* Please Note that once you update to this code, you will need to delete the HDF5 file that is created in MyTopDir after every time that you run `daq_application -c stdin://sourcecode/minidaqapp/test/slightlyreal-minidaq-app.json`