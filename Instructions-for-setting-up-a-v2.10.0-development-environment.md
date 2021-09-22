### Instructions for setting up a v2.10.0 software area
22-Sep-2021 - Work in progress (the following steps have been verified to work)

1. create a new software area based on the 15-Sep nightly build (see step 1.iv for the exact `dbt-create` command to use)
   1. The steps for this are based on the [latest instructions for daq-buildtools](https://dune-daq-sw.readthedocs.io/en/latest/packages/daq-buildtools)
   1. As always, you should verify that your computer has access to _/cvmfs/dunedaq.opensciencegrid.org_
   1. If you are using one of the _np04daq_ computers, enable the web proxy:
      ```
      source ~np04daq/bin/web_proxy.sh
      ```
   1. Here are the steps for creating the new software area:
      ```
      cd <directory_above_where_you_want_the_new_v2.10_software_area>
      source /cvmfs/dunedaq.opensciencegrid.org/setup_dunedaq.sh
      setup_dbt dunedaq-v2.8.0
      dbt-create.sh -n N21-09-15 <work_dir>
      cd <work_dir>
      ```
   1. Please note that if you are following these instructions on a computer on which the MiniDAQ has never been run before, there are several _system_ packages that may need to be installed on that computer.  These are mentioned in [this script](https://github.com/DUNE-DAQ/daq-docker/blob/develop/sl7-minimal/Dockerfile).  To check whether a particular one is already installed, you can use a command like `yum list libzstd` and check whether the package is listed under `Installed Packages`.
1. add any necessary repositories to the /sourcecode area. These will be packages that have **very** recent changes that didn't get included in the nightly build.  This step is split into two parts: the cloning of the repositories (with appropriate choices for the branches), and checkouts of particular commits. From these two, you can choose what level of latest-and-greatest code you use. Choosing the HEAD of the respective branches (Step 2.i alone) will get you the truly latest code, but this choice has the possibility of a little bit of instability. Choosing the suggested commit hashes (Steps 2.i and 2.ii) will give you recent code that has been verified to build and run. 
   1. clone the repositories (the following block has some extra directory checking; it can all be copy/pasted into your shell window)
        ```
        # change directory to the "sourcecode" subdir, if possible and needed
        if [[ -d "sourcecode" ]]; then
            cd sourcecode
        fi
        # double-check that we're in the correct subdir
        current_subdir=`echo ${PWD} | xargs basename`
        if [[ "$current_subdir" != "sourcecode" ]]; then
            echo ""
            echo "*** Current working directory is not \"sourcecode\", skipping repo clones"
        else
            # finally, do the repo clones
            git clone https://github.com/DUNE-DAQ/minidaqapp.git -b develop
            cd ..
        fi
        ```
    1. check out specific commits (has directory checking; can all be copy/pasted)
        ```
        # change directory to the "sourcecode" subdir, if possible and needed
        if [[ -d "sourcecode" ]]; then
            cd sourcecode
        fi
        # double-check that we're in the correct subdir
        current_subdir=`echo ${PWD} | xargs basename`
        if [[ "$current_subdir" != "sourcecode" ]]; then
            echo ""
            echo "*** Current working directory is not \"sourcecode\", skipping specific commit checkouts"
        else
            # finally, do the desired checkouts
            cd minidaqapp; git checkout 6ad196b48; cd ..
            cd ..
        fi
        ```
1. setup the work area and build the software
   ```
   dbt-workarea-env
   dbt-build.sh
   ```
1. download a raw data file ([CERNBox link](https://cernbox.cern.ch/index.php/s/7qNnuxD8igDOVJT/download)) and put it into ./ (if you put the data anywhere else you'll need to specify that location when you run the `confgen` scripts below).
   * e.g. `curl -o frames.bin -O https://cernbox.cern.ch/index.php/s/7qNnuxD8igDOVJT/download`
1. `python -m minidaqapp.nanorc.mdapp_multiru_gen --host-ru localhost <other_options> <subdir name to use for generated config files>`
   * e.g. `python -m minidaqapp.nanorc.mdapp_multiru_gen --host-ru localhost -d ./frames.bin -o . -s 10 mdapp_4proc`
1. `nanorc <config name> boot init conf start <run number> wait 2 resume wait 60 pause wait 2 stop scrap terminate`
   * e.g. `nanorc mdapp_4proc boot init conf start 111 wait 2 resume wait 60 pause wait 2 stop scrap terminate`
   * or, you can simply invoke `nanorc mdapp_4proc` itself and input the commands individually
   * &#x1F538;Please Note:&#x1F538; Triggers will not be generated until after a `resume` command is issued (no pause is necessary, so the order of commands to issue is: init, conf, start, resume)
   * &#x1F53A;Also Please Note:&#x1F53A; On the np04 DAQ cluster, the HTTP proxy must be disabled in order to get _nanorc_ to run correctly.  This can be done with `unset HTTPS_PROXY; unset HTTP_PROXY; unset https_proxy; unset http_proxy`.
1. You can generate a configuration with multiple readout processes by adding "--host-run" command-line options:
   1. multiple readout processes
      * `python -m minidaqapp.nanorc.mdapp_multiru_gen --host-ru localhost --host-ru localhost [...] <other_options> mdapp_Nproc`
      * `nanorc mdapp_Nproc ...`
1. When you return to working with the software area after logging out, the steps that you'll need to redo are the following:
   * `cd <work_dir>`
   * `source /cvmfs/dunedaq.opensciencegrid.org/setup_dunedaq.sh`
   * `setup_dbt dunedaq-v2.8.0`
   * `dbt-workarea-env`
   * `dbt-build.sh`  # if needed

### Instructions for using the `hdf5_dump.py` script
This script can be used to print out information from the HDF5 raw data files.  To invoke it use
* `python3 <path>/hdf5_dump.py -f <filename> -p both`

where
* `<path>` is one of
   * `$DBT_AREA_ROOT/sourcecode/dfmodules/scripts/hdf5dump` (if you have the _dfmodules_ repo checked out in your software area), or
   * `$DFMODULES_FQ_DIR/dfmodules/bin/hdf5dump` (otherwise)

To see the list of available command-line options to the script use
   * `python3 <path>/hdf5_dump.py -h`

### Dumping the binary content of a certain block from HDF5 file
To do that, there is a dedicated script that creates a binary file: `h5dump-shared`.
It requires as an input:
 * the path of the block we need to dump - `-d`
 * The output binary file name - `-o`
 * the HDF5 file to be dumped 
 
An example is:
```bash
h5dump-shared -d TriggerRecord00001/TPC/APA000/Link00 -bLE -o old.bin swtest_run000500_0000_eflumerf_20210512T133557.hdf5 
```

### Sample integration tests

There are a few integration tests available in the _integtest_ directory of the _dfmodules_ package.  To run them, we suggest adding the _dfmodules_ package to your software area, rebuilding your area, `cd sourcecode/dfmodules/integtest`, and cat the README file to view the suggestions listed within it.  (Those suggestions are along the lines of downloading an appropriate input data file and running a test with a command like `pytest -s four_process_quick_test.py --frame-file $PWD/frames.bin`.)

### Monitoring the system

When running with _nanorc_, metrics reports appear in the `info_*.json` files that are produced (e.g. `info_dataflow_<portno>.json`).  We can collate these, grouped by metric name, using `python -m opmonlib.info_file_collator info_*.json` (default output file is `opmon_collated.json`).

It is also possible to monitor the system using a [graphic interface](https://github.com/DUNE-DAQ/minidaqapp/wiki/Graphic-process-monitoring).

### Steps to enable and view TRACE debug messages 

Here are suggested steps for enabling TRACE debug statements:
* set up your software area, if needed (e.g. `cd <work_dir>; source /cvmfs/dunedaq.opensciencegrid.org/setup_dunedaq.sh; setup_dbt dunedaq-v2.8.0; dbt-workarea-env`)
* `export TRACE_FILE=$DBT_AREA_ROOT/log/${USER}_dunedaq.trace`
   * for example, `export TRACE_FILE=/afs/cern.ch/work/b/biery/public/dunedaq/current/log/biery_dunedaq.trace`
* run the application using the `nanorc` commands described above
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

When using the `minidaqapp.nanorc.mdapp_multiru_gen` configuration generator (which these instructions do), you automatically get TRACE messages enabled in your `daq_applications`. However, you may need to take some steps to enable the particular TRACE message(s) that you are interested in.

To do that, you can use the following steps
1. set up your software environment, if needed
   ```
   cd <work_dir>
   source /cvmfs/dunedaq.opensciencegrid.org/setup_dunedaq.sh
   setup_dbt dunedaq-v2.8.0
   dbt-workarea-env
   ```
1. indicate which memory-mapped file on disk you want to use as your TRACE memory buffer (and with this, enable TRACE in your shell environment)
   ```
   export TRACE_FILE=/tmp/trace_buffer_${HOSTNAME}_${USER}
   ```
1. examine the TRACE levels that are already enabled
   * This is done with the `tlvls` command.  When you run this command, you will see a table of TRACE names and corresponding enabled levels. The "maskM" column in the table lists bitmasks of the enabled TRACE levels for messages sent to the TRACE "memory" destination. (The "M" in "maskM" corresponds to the "memory" output destination, and this destination is sometimes referred to as the "fast path" or the "TRACE memory buffer".)  The bitmasks in the "maskS" column correspond to the enabled levels for the "slow path" which is often directed to the console or a log file.  The bitmasks in the "maskT" column are for "triggers", which are beyond the scope of this overview.

<details><summary>Details about how TRACE is enabled in the confgen script</summary>
  (For people interested, here is what is done
</details>

### Compile errors with `nwqueueadapters`

In some rare circumstances, you may get compile errors like this:

```
In file included from .../sourcecode/nwqueueadapters/include/nwqueueadapters/NetworkToQueue.hpp:19,
                 from .../sourcecode/nwqueueadapters/include/nwqueueadapters/AdapterMacros.hpp:14,
                 from .../sourcecode/dfmessages/plugins/TriggerDecisionTokenNQ.cpp:10:
.../sourcecode/nwqueueadapters/include/nwqueueadapters/NetworkObjectReceiver.hpp:14:10: fatal error: nwqueueadapters/networkobjectreceiver/Nljs.hpp: No such file or directory
```

If this occurs, simply re-run `dbt-build.sh`, and the build should succeed on the second attempt. (If it does not, please report the problem on the #np04-daq-integration slack channel).

### Occasional command timeouts at the start of the day

Many people have noticed that the first attempt (or first few attempts) to run a MiniDAQ system with _nanorc_ on a given computer system, after being away for a while, can experience timeouts waiting for the commands to be delivered to the `daq_applications`.  This is still being investigated, and there are a couple of options:  simply try again, or increase the time that _nanorc_ waits for replies by using its `--timeout <value>` option.

### Persistent trouble delivering commands to processes on the NP04 DAQ cluster

This is likely because the HTTP proxy environmental variables have not been unset.  Please try

* `unset HTTPS_PROXY; unset HTTP_PROXY; unset https_proxy; unset http_proxy`

and remember to re-set these env vars when you next want to interact with systems on the wider web, e.g. GitHub.



<!--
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
-->
