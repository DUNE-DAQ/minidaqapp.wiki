### Instructions for setting up a v2.4.0 software area
17-Mar-2021

&#x1F53A;Note&#x1F53A; that there is a script available that takes care of step 2.  That script is [here](https://raw.githubusercontent.com/DUNE-DAQ/minidaqapp/feature/SampleSetupScript/scripts/setup_mdapp_env_for_2.4.sh) (it's in the _minidaqapp_ repo, on the _feature/SampleSetupScript_ branch, in the _scripts_ subdir). 

To run it, please **source** it (e.g. `source <filename>`) and do this from the top level of your new software area (i.e. `MyTopDir`).

&#x1F53A;Note:&#x1F53A; For now the configuration of OPMON is managed through environment variables: DUNEDAQ_OPMON_INTERVAL sets the interval in seconds between calling get_info (0 means disabled!), DUNEDAQ_OPMON_LEVEL allows to set the level for get_info. Note that get_info is called on the DAQ modules only in states CONFIGURED/RUNNING.

1. create a new software area using the `instructions for dunedaq-v2.4.0` (needs link) (very roughly: `source daq-buildtools/dbt-setup-env.sh`, `dbt-create.sh dunedaq-v2.4.0 <work_dir>`  )
   * &#x1F53A;Please Note&#x1F53A; that you should update the version of your existing daq-buildtools cloned area to tag v2.3.0.
1. add the following repositories to the /sourcecode area: (actually, these are optional since the correct versions should be picked up from the base release)
   * `cd sourcecode`
   * `git clone https://github.com/DUNE-DAQ/dataformats.git -b v2.0.0`
   * `git clone https://github.com/DUNE-DAQ/dfmessages.git -b v2.0.0`
   * `git clone https://github.com/DUNE-DAQ/dfmodules.git -b v2.0.2`
   * `git clone https://github.com/DUNE-DAQ/flxlibs.git -b v1.0.0`
   * `git clone https://github.com/DUNE-DAQ/ipm.git -b v2.0.1`
   * `git clone https://github.com/DUNE-DAQ/nwqueueadapters.git -b v1.2.0`
   * `git clone https://github.com/DUNE-DAQ/readout.git -b v1.2.0`
   * `git clone https://github.com/DUNE-DAQ/serialization.git -b v1.1.0`
   * `git clone https://github.com/DUNE-DAQ/trigemu.git -b v2.1.0`
   * `git clone https://github.com/DUNE-DAQ/minidaqapp.git -b v2.1.2`
   * `cd ..`
1. `dbt-setup-build-environment`
1. `dbt-build.sh --install` (this step is optional unless you checkout the packages into `sourcecode` directory, other than using pre-installed versions on cvmfs) 
1. `dbt-setup-runtime-environment`
1. download a raw data file ([CERNBox link](https://cernbox.cern.ch/index.php/s/VAqNtn7bwuQtff3/download)) and put it into ./ (if you put the data anywhere else you'll need to modify the json file accordingly).
1. `python -m minidaqapp.fake_app_confgen -d ./frames.bin -o '.' my_minidaq_config.json`
1. `daq_application --name mdapp_test -c stdin://./my_minidaq_config.json`
   * &#x1F538;Please Note&#x1F538; Triggers will not be generated until after a `resume` command is issued (no pause is necessary, so the order of commands to issue is: init, conf, start, resume)
   * &#x1F538;Please Note&#x1F538; this configuration should generate trigger records with 2 links each, at 1 Hz.
   * we can also use a different configuration that uses fake data sources
      * `python -m dfmodules.testapp_noreadout_confgen -d ./frames.bin -o '.' ./testapp_noreadout_config.json`
      * `daq_application --name mdapp_test -c stdin://./testapp_noreadout_config.json`
1. :new: You can generate 2 configuration files to run separately the trigger from the readout/df application.
    1. Pick the machines you want to run the DF process and the trigemu process on, and find their IP addresses.                                                                                                                                       
    1. Run `python -m minidaqapp.rudf_trg --host-ip-df $IP_ADDRESS_OF_DF_HOST --host-ip-trigemu $IP_ADDRESS_OF_TRIGEMU_HOST` which will produce                                                                                                                   
       `minidaqapp-ruemu_df.json` and  `minidaqapp-trgemu.json`                                                                                                                                                                                           
    1. On the DF process host, run the DF configuration, eg with `daq_application --name df -c stdin://minidaqapp-ruemu_df.json`                                                                                                                       
    1. On the trigemu process host, run the trigemu configuration, eg with `daq_application --name trigemu -c stdin://minidaqapp-trgemu.json`                                                                                                          
    1. Send `init` to the DF process and then to the trigemu process. Repeat with `conf` and `start`.                                                                                                                                                  
    1. Send `resume` to the trigemu process to start triggers flowing                                                                                                                                                                                  
    1. Send `stop` to both processes when done


### Steps to enable and view TRACE debug messages 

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
The tool can be used to parse both TriggerRecordHeaders and FragmentHeaders. There is also a sample HDF5 output file in the `dfmodules/scripts` repository.
To run the script:
* For TriggerRecordHeaders:  `python3 hdf5_dump.py -f sample.hdf5 -TRH`
* For FragmentHeaders:  `python3 hdf5_dump.py -f sample.hdf5 -H`

<!-- 

1. If you wish to change rate in the course of a run, this is best done using the REST command interface for command distribution. To do this you should have built the restcmd package, together with the rest of the software.
   * Open 2 terminals (let's assume on the same host); 
   * In one terminal run: `daq_application -c rest://localhost:12345`;
   * In the other terminal run: `send-restcmd.py --interactive --file ./minidaq-app-fake-readout.json`;
   * give the run control commands in the second terminal and start the run;
   * Ctrl-c the python application, change the trigger rate using the instructions of the next section.
   * run again: `send-restcmd.py --interactive --file ./minidaq-app-fake-readout.json`;
   * send the *pause* and then the *resume* commands.

### Suggestions for modifying the configuration

The configuration jsonnet file has been prepared in a way that it allows to easily change the parameters that users will want to change often. Those are: the run number, the number of data links, the trigger rate, the downscaling in clock frequency (to run on slow/shared hosts).

In order to generate a new configuration file you can issue this command, from your work area:

`moo -M ./install/minidaqapp/share/schema/minidaqapp -A TRIGGER_RATE_HZ=1.0 -A RUN_NUMBER=333 -A NUMBER_OF_DATA_PRODUCERS=2 -A DATA_RATE_SLOWDOWN_FACTOR=10 compile minidaq-app-fake-readout.jsonnet > minidaq-app-fake-readout.json`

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
* For FragmentHeaders:  `python3 hdf5_dump.py -f sample.hdf5 -H`(dbt-pyvenv) [biery@mu2edaq13 minidaqapp.wiki]$ 
-->

### Description of metrics that might be useful for debugging
We introduced some metrics to understand the issue and the origin of obsolete fragments in the trigger receiver. They are:
 * `total_fragments` : Number of total fragments in the module buffers (books)
 * `trigger_decisions` : Number of trigger decisions in the module buffers that are awaiting for the corresponding triggers
 * `populated_trigger_iss` : Number of trigger ID with at least an associated fragment in the books
 * `old_fragments` : Number of fragments that are too old with respect to the current time. "Too old" is configurable. To be precise the current time is the TS of the latest trigger decision received by the module. 
 * `old_trigger_ids` : Number of Trigger IDs with a fragment that falls under the "old_fragments" category. 

How the 2 middle metrics are with respect to one another is useful to understand what is happening. 
* `trigger_decisions` = `populated_trigger_ids` : this is the normal operating condition. When the system is far from stressed, they usually are both 0. Still, it does not necessary means all is right. In this condition if `old_fragments` is not 0, it can mean that some fragments are missing and therefore a trigger record cannot be created. 
* `trigger_decisions` > `populated_trigger_ids` : when this condition persists, we might have some issue with the fragment generator: some requests are late to be processed by the fragment generator
* `trigger_decisions` < `populated_trigger_ids` : This is probably the most problematic situation. It means that either the fragment generator is producing fragments without a trigger decision, or that a trigger decision has been converted into a trigger record and written to disc, yet some fragments were left behind. 


