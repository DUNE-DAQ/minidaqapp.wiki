### Instructions for setting up a v2.6.0 software area
12-Apr-2021 - Work in progress, only part of this has been updated...

1. create a new software area using the [instructions for dunedaq-v2.4.0](https://dune-daq-sw.readthedocs.io/en/latest/packages/daq-buildtools/Compiling-and-running/) (very roughly: `source daq-buildtools/dbt-setup-env.sh`, `dbt-create.sh dunedaq-v2.4.0 <work_dir>`, `cd <work_dir>`)
   * &#x1F53A;Please Note&#x1F53A; that you should update the version of any existing daq-buildtools cloned area to tag dunedaq-v2.4.0
1. add the following repositories to the /sourcecode area (the commit hashes and tags that are provided for many of the repositories provide a little bit of stability compared to the bleeding-edge model of using the HEAD of `develop` branches, but of course, you can choose what level of stability you want):
   * `cd sourcecode`
   * `git clone https://github.com/DUNE-DAQ/dataformats.git -b develop`
      * `cd dataformats; git checkout 096f0b7a; cd ..`
   * `git clone https://github.com/DUNE-DAQ/dfmessages.git -b eflumerf/FixDataRequestSerialization`
      * `cd dfmessages; git checkout 98b201dd; cd ..`
   * `git clone https://github.com/DUNE-DAQ/dfmodules.git -b develop`
      * `cd dfmodules; git checkout c8b48ec3; cd ..`
   * `git clone https://github.com/DUNE-DAQ/ipm.git -b develop`
      * `cd ipm; git checkout 2e37e4c4; cd ..`
   * #`git clone https://github.com/DUNE-DAQ/nwqueueadapters.git -b develop`
      * #`cd nwqueueadapters; git checkout 626db13c; cd ..`
   * `git clone https://github.com/DUNE-DAQ/readout.git -b develop`
      * `cd readout; git checkout d270d650; cd ..`
   * `git clone https://github.com/DUNE-DAQ/serialization.git -b develop`
      * `cd serialization; git checkout 8021b03d; cd ..`
   * `git clone https://github.com/DUNE-DAQ/trigemu.git -b develop`
      * `cd trigemu; git checkout 3223b865; cd ..`
   * `git clone https://github.com/DUNE-DAQ/minidaqapp.git -b develop`
      * `cd minidaqapp; git checkout eflumerf/3proc_configgen; cd ..`
   * `cd ..`
1. `git clone https://github.com/DUNE-DAQ/nanorc.git -b v1.1.1`
1. `dbt-setup-build-environment`
1. `pip install -r nanorc/requirements.txt`
1. `dbt-build.sh --install`
1. `dbt-setup-runtime-environment`
1. download a raw data file ([CERNBox link](https://cernbox.cern.ch/index.php/s/VAqNtn7bwuQtff3/download)) and put it into ./ (if you put the data anywhere else you'll need to specify that location when you run the `confgen` scripts below).
1. `python -m minidaqapp.nanorc.mdapp_3proc_gen <options> <subdir name to use for generated config files>`
   * e.g. `python -m minidaqapp.nanorc.mdapp_3proc_gen -d $HOME/scratch/frames.bin -o . -s 10 mdapp_3proc`
1. `./nanorc/nanorc/py <config name> boot init conf start <run number> wait 2 resume wait 60 pause wait 2 stop scrap terminate`
   * e.g. `nanorc mdapp_3proc boot init conf start 4011200 wait 2 resume wait 60 pause wait 2 stop scrap terminate`
   * or, you can simply invoke `./nanorc/nanorc.py` itself and input the commands individually



***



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
