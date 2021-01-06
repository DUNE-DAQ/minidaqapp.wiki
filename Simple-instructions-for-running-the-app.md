
### Steps as of 05-Jan-2021

1. create a new software area using the instructions for dunedaq-v2.0.0
1. add the following repositories to the /sourcecode area:
   * `git clone https://github.com/DUNE-DAQ/appfwk.git`
   * `git clone https://github.com/DUNE-DAQ/daq-cmake.git -b develop`
   * `git clone https://github.com/DUNE-DAQ/dataformats.git`
   * `git clone https://github.com/DUNE-DAQ/dfmessages.git`
   * `git clone https://github.com/DUNE-DAQ/dfmodules.git`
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
   * Please Note that youu will need to delete the HDF5 file that is created in MyTopDir after every time that you run this command since the current DataWriter does not allow existing files to be over-written.


set the TRACE_FILE env variable
run the application
exit the app
run "tlvls" (shows all of the levels
enable some levels (with "tonM -n DataWriter 27")
run the app again
tshow - | more (entries are in reverse time order)
