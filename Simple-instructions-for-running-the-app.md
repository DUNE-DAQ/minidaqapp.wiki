&#x1F534; *These instructions show how to run a pre-defined configuration. In the minidaqapp package you can modify the jsonnet file in the schema directory to change parameters such as number of links, trigger rate, etc.* &#x1F534;

### Steps as of 13-Jan-2021

1. create a new software area using the [instructions for dunedaq-v2.0.0](https://github.com/DUNE-DAQ/appfwk/wiki/Compiling-and-running-under-v2.0.0)
1. add the following repositories to the /sourcecode area:
   * `git clone https://github.com/DUNE-DAQ/appfwk.git`
   * `git clone https://github.com/DUNE-DAQ/daq-cmake.git`
   * `cd daq-cmake ; git checkout c05559978dc ; cd ..`
   * `git clone https://github.com/DUNE-DAQ/dataformats.git -b v1.0.0`
   * `git clone https://github.com/DUNE-DAQ/dfmessages.git -b v1.0.0`
   * `git clone https://github.com/DUNE-DAQ/dfmodules.git -b v1.0.0`
   * `git clone https://github.com/DUNE-DAQ/trigemu.git -b v1.0.0`
   * `git clone https://github.com/DUNE-DAQ/readout.git -b v1.0.0`
   * `git clone https://github.com/DUNE-DAQ/minidaqapp.git -b v1.0.0`
   * `git clone https://github.com/DUNE-DAQ/restcmd.git` (optional)

1. add HighFive setup line to your .dunedaq_area file:
    ```
    3d2
    <     "/cvmfs/dune.opensciencegrid.org/dunedaq/DUNE/products_dev" 
    23d21
    <     "highfive v2_2_2 e19:prof"
    ```
1. add the needed repositories to the sourcecode/CMakeLists.txt file:
    ```
    < set(build_order "daq-cmake" "logging" "cmdlib" "restcmd" "appfwk" "dataformats" "dfmessages" "readout" "trigemu" "dfmodules")
    ```
1. `setup_build_environment`
1. `build_daq_software.sh --install`
1. `setup_runtime_environment`
1. download a raw data file ([CERNBox link](https://cernbox.cern.ch/index.php/s/VAqNtn7bwuQtff3/download)) and put it into /tmp (if you put the data anywhere else you'll need to modify the json file accordingly).
1. `daq_application -c stdin://sourcecode/minidaqapp/test/minidaq-app-fake-readout.json`
   * &#x1F538;Please Note&#x1F538; that you will need to delete the HDF5 file that is created in /tmp (or wherever directory you have configured for the data file writing) after every time that you run this command since the current DataWriter does not allow existing files to be over-written.
   * &#x1F538;Please Note&#x1F538; Triggers will not be generated until after a `resume` command is issued (no pause is necessary, so the order of commands to issue is: init, conf, start, resume)
   * &#x1F538;Please Note&#x1F538; this configuration should generate trigger records with 2 links each. The correct fragment headers are filled, but the raw data are 0 size. You can increase the number of links by changing the _minidaq-app-fake-readout.jsonnet_ schema file and regenerating the json.

1. If you wish to change rate in the course of a run, this is best done using the REST command interface for command distribution. To do this you should have built the restcmd package, together with the rest of the software.
   * Open 2 terminals (let's assume on the same host); 
   * In one terminal run: `daq_application -c rest://localhost:12345`;
   * In the other terminal run: `python ./sourcecode/restcmd/scripts/send-restcmd.py --interactive --file sourcecode/minidaqapp/test/minidaq-app-fake-readout.json`;
   * give the run control commands in the second terminal and start the run;
   * Ctrl-c the python application, change the value of the _trigger_interval_ticks_ parameter for the _resume_ command parameters in the `minidaq-app-fake-readout.json` file.
   * run again: `python ./sourcecode/restcmd/scripts/send-restcmd.py --interactive --file sourcecode/minidaqapp/test/minidaq-app-fake-readout.json`;
   * send the *pause* and then the *resume* commands.

### Suggestions for modifying the configuration

The configuration jsonnet file has been prepared in a way that it allows to easily change the parameters that users will want to change often. Those are: the run number, the number of data links, the trigger rate, the downscaling in clock frequency (to run on slow/shared hosts).

In order to generate a new configuration file you can issue this command, from your work area:

`moo -M ./install/minidaqapp/share/schema/minidaqapp -A TRIGGER_RATE_HZ=1.0 -A RUN_NUMBER=333 -A NUMBER_OF_DATA_PRODUCERS=2 -A DATA_RATE_SLOWDOWN_FACTOR=10 compile minidaq-app-fake-readout.jsonnet > my_minidaq-app-fake-readout.json`

### Steps to enable and view ERS and TRACE debug messages 

In the code, we have added ERS and TRACE statements to provide additional debugging information beyond what is output with ERS_LOG and ERS_INFO.  

To enable ERS debug messages, use `export TDAQ_ERS_DEBUG_LEVEL=N` to display messages up to and including N.  These messages are printed to the console.

Here are suggested steps for enabling TRACE debug statements:
* `export TRACE_FILE=<MyTopDir>/log/<MyUserName>_dunedaq.trace`
   * for example, `export TRACE_FILE=/afs/cern.ch/work/b/biery/public/dunedaq/current/log/biery_dunedaq.trace`
* run the application using the `daq_application` command above
   * this populates the list of already-enabled TRACE levels so that you can view them in the next step
* run `tlvls`
   * this command outputs a list of all the TRACE names that are currently known, and which levels are enabled for each name
* enable levels with `tonM -n <TRACE NAME> <level>`
   * for example, `tonM -n DataWriter DEBUG+17`
* re-run `tlvls` to confirm that the expected level is now set
* re-run the application
* view the TRACE messages using `tshow | tdelta -ct 1 | more`
   * note that the messages are displayed in reverse time order

A couple of additional notes:
* For user-defined TRACE debug messages, the "level" that is displayed in the 7th column of the `tshow` output is relative to TLVL_DEBUG.  If we use the TLVL_DEBUG offset when specifying levels in our code, then it should be easy to translate between what we see in the code and what we see from `tshow`.  Otherwise, please be aware of the offset.  And, of course, when we look at the enabled levels with `tlvls`, we will need to remember to take into account the offset (which appears to be 8).
* There are many other TRACE 'commands' that allow you to enable and disable messages.  For example,
   * `tonMg <level>` enables the specified level for *all* TRACE names (the "g" means global in this context)
   * `toffM -n <TRACE NAME> <level>` disables the specified level for the specified TRACE name
   * `toffMg <level>` disables the specified level for *all* TRACE names
   * `tlvlM -n <TRACE name> <mask>` enables all of the levels specified in the bitmask

### Instructions to use the `hdf5_dump.py` tool
Install the h5py python module on your local machine, `sudo pip3 install h5py`, or in your _dunedaq_ development environment, `setup_build_environment; pip3 install h5py`.

The tool can be used to parse both TriggerRecordHeaders and FragmentHeaders. There is also a sample HDF5 output file in the `dfmodules/scripts` repository.
To run the script:
* For TriggerRecordHeaders:  `python3 hdf5_dump.py -f sample.hdf5 -TRH`
* For FragmentHeaders:  `python3 hdf5_dump.py -f sample.hdf5 -H`