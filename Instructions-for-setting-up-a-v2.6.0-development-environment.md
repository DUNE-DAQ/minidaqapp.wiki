### Instructions for setting up a v2.6.0 software area
17-May-2021 - Work in progress (the following steps have been verified to work)

For reference, repo tags for the v2.6.0 release are being collected [here](https://docs.google.com/spreadsheets/d/1A-r7gVCYf5yGpxJDVfnEArpu8zibig3UJoTlNF-q7uI). And, here are links to testing pages from previous releases: [v2.4.0 spreadsheet](https://docs.google.com/spreadsheets/d/1MyG_ZpHe1fNnICCN-7uIvo7mY9mTH9diT4Roh0HYJnY/edit#gid=0), [v2.2.0 and v2.4.0 Wiki page](https://github.com/DUNE-DAQ/minidaqapp/wiki/Reminders-about-tests-that-we-want-to-run)

&#x1F53A;Please Note&#x1F53A; that on 30-Apr, the `nanorc/mdapp_multiproc_gen.py` script was renamed to `nanorc/mdapp_multiru_gen.py`.  This affects the commands that you run in steps 9 and 11.ii.

&#x1F53A;Also, Please Note&#x1F53A; that on 04-May, several repositories were added to these instructions, and steps 4 and 5 were added to include them in the build order.  (The commands in steps 3-7 should still be able to be copied from this page and pasted into your shell window...)

1. create a new software area using the [instructions for dunedaq-v2.4.0](https://dune-daq-sw.readthedocs.io/en/latest/packages/daq-buildtools/Compiling-and-running/) (very roughly: `source daq-buildtools/dbt-setup-env.sh`, `dbt-create.sh dunedaq-v2.4.0 <work_dir>`, `cd <work_dir>`)
   * &#x1F53A;Please Note&#x1F53A; that you should update the version of any existing daq-buildtools cloned area to tag dunedaq-v2.4.0
1. add the necessary repositories to the /sourcecode area.  This step is split into two parts: the cloning of the repositories (with appropriate choices for the branches), and checkouts of particular commits.  From these two, you can choose what level of latest-and-greatest code you use.  Choosing the HEAD of the respective branches (Step 2.i alone) will get you the truly latest code, but this choice has the possibility of a little bit of instability.  Choosing the suggested commit hashes (Steps 2.i **and** 2.ii) will give you recent code that has been verified to build and run.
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
            git clone https://github.com/DUNE-DAQ/appfwk.git -b develop
            git clone https://github.com/DUNE-DAQ/dataformats.git -b develop
            git clone https://github.com/DUNE-DAQ/dfmessages.git -b develop
            git clone https://github.com/DUNE-DAQ/dfmodules.git -b develop
            git clone https://github.com/DUNE-DAQ/ipm.git -b develop
            git clone https://github.com/DUNE-DAQ/nwqueueadapters.git -b develop
            git clone https://github.com/DUNE-DAQ/rcif.git -b develop
            git clone https://github.com/DUNE-DAQ/readout.git -b develop
            git clone https://github.com/DUNE-DAQ/serialization.git -b develop
            git clone https://github.com/DUNE-DAQ/timinglibs.git -b develop
            git clone https://github.com/DUNE-DAQ/trigger.git -b develop
            git clone https://github.com/DUNE-DAQ/triggeralgs.git -b master
            git clone https://github.com/DUNE-DAQ/trigemu.git -b develop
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
            cd appfwk; git checkout ebb400c6; cd ..
            cd dataformats; git checkout 4591fe84; cd ..
            cd dfmessages; git checkout ce10c0a1; cd ..
            cd dfmodules; git checkout 26d9b358; cd ..
            cd ipm; git checkout 17d99a23; cd ..
            cd nwqueueadapters; git checkout d13f14aa; cd ..
            cd rcif; git checkout 934d31cf; cd ..
            cd readout; git checkout ae5e2623; cd ..
            cd serialization; git checkout 22f69b76; cd ..
            cd timinglibs; git checkout 734baeaf; cd ..
            cd trigger; git checkout e2c59c53; cd ..
            cd triggeralgs; git checkout aaead253; cd ..
            cd trigemu; git checkout e2a0df29; cd ..
            cd minidaqapp; git checkout ee78f002; cd ..
            cd ..
        fi
        ```
1. clone a copy of the _nanorc_ repository
    ```
    git clone https://github.com/DUNE-DAQ/nanorc.git -b v1.1.1
    dbt-setup-build-environment
    pip install -r nanorc/requirements.txt
    ```
    <details for np04> In `np04` machines, we have to setup a proxy or the installation of nanorc fails. Before inalling nanorc via pip just call `export HTTPS_PROXY=http://np04-webgw1.cern.ch:3128`. If you want to run nanorc in the same window, the proxy has to be disabled. 
    </details for np04>
1. `sed -i 's/"timing" "timinglibs"//' sourcecode/dbt-build-order.cmake` # (prepare for the move of the timinglibs repo earlier in the build order)
1. `sed -i 's/"trigemu" "influxopmon"/"trigemu" "triggeralgs" "timing" "timinglibs" "trigger" "influxopmon"/' sourcecode/dbt-build-order.cmake` # (add the triggeralgs and trigger repos to the build order)
1. `dbt-build.sh` # (build the software)
1. `dbt-setup-runtime-environment`
1. download a raw data file ([CERNBox link](https://cernbox.cern.ch/index.php/s/VAqNtn7bwuQtff3/download)) and put it into ./ (if you put the data anywhere else you'll need to specify that location when you run the `confgen` scripts below).
1. `python -m minidaqapp.nanorc.mdapp_multiru_gen --host-ru localhost <other_options> <subdir name to use for generated config files>`
   * e.g. `python -m minidaqapp.nanorc.mdapp_multiru_gen --host-ru localhost -d ./frames.bin -o . -s 10 mdapp_4proc`
1. `./nanorc/nanorc/py <config name> boot init conf start <run number> wait 2 resume wait 60 pause wait 2 stop scrap terminate`
   * e.g. `./nanorc/nanorc.py mdapp_4proc boot init conf start 111 wait 2 resume wait 60 pause wait 2 stop scrap terminate`
   * or, you can simply invoke `./nanorc/nanorc.py mdapp_4proc` itself and input the commands individually
   * &#x1F538;Please Note&#x1F538; Triggers will not be generated until after a `resume` command is issued (no pause is necessary, so the order of commands to issue is: init, conf, start, resume)
1. Other nanorc-based configurations are available:
   1. two-processes
      * `python -m minidaqapp.nanorc.mdapp_gen <options> mdapp_2proc`
      * `./nanorc/nanorc.py mdapp_2proc ...`
   1. multiple readout processes
      * `python -m minidaqapp.nanorc.mdapp_multiru_gen --host-ru localhost --host-ru localhost [...] <other_options> mdapp_Nproc`
      * `./nanorc/nanorc.py mdapp_Nproc ...`
1. There is also a configuration available for use with the stdin command facility
   * `python -m minidaqapp.fake_app_confgen -d ./frames.bin -o '.' my_minidaq_config.json`
   * `daq_application --name mdapp_test -c stdin://./my_minidaq_config.json`
      * commands are `init, conf, start, resume, pause, stop, scrap`; `<ctrl-d>` to exit
1. When you return to working with the software area after logging out, the steps that you'll need to redo are the following:
   * `cd <work_dir>`
   * `source <path>/daq-buildtools/dbt-setup-env.sh`
   * `dbt-setup-build-environment`
   * `dbt-build.sh` (if you've changed the code and need to re-build)
   * `dbt-setup-runtime-environment`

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

### Description of available metrics

When running with _nanorc_, metrics reports appear in the `info_*.json` files that are produced (e.g. `info_dataflow_<portno>.json`).

### Steps to enable and view TRACE debug messages 

_Returning soon..._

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
