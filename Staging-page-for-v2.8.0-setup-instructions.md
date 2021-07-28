### **DRAFT** - Instructions for setting up a v2.8.0 software area
Warning: this page does not contain the official instructions.  Instead, it is a scratch area that is used to prepare the instructions before officially posting them.  Please see [[Instructions for setting up a v2.8.0 development environment]] for the official instructions.


The following steps describe how to use the official _dunedaq-v2.6.0_ release as the basis for your software area.  An alternative is to use a recent nightly build as the base for your software area.  Instructions for doing that are included [at the bottom of this page](#steps-for-creating-a-software-area-based-on-a-recent-nightly-build).  We recommend that people start using nightly builds as the basis for their software areas _now_ (so please read through Step 1, then look at the instructions at the bottom of the page).

&#x1F53A;Please Note&#x1F53A; that as of 26-Jul-2021, we need to start using a recent version of _daq-buildtools_. As part of that, step 1 in these instructions has changed. Please update your copy of _daq-buildtools_.

1. create a new software area 
   1. The steps for this are based on the [latest instructions for daq-buildtools](https://github.com/DUNE-DAQ/daq-buildtools/blob/develop/docs/README.md)
   1. It is recommended to clone the _daq-buildtools_ repository _outside_ of any dunedaq v2.8 software area so that it can be used for multiple software areas and can be updated independently. These instructions include that feature.
   1. As always, you should verify that your computer has access to _/cvmfs/dunedaq.opensciencegrid.org_
   1. Here are the steps for checking out _daq-buildtools_ (&#x1F53A;New Tag on 26-Jul&#x1F53A;):
      ```
      cd <your_general_software_area>  # whatever directory you use for cloning general-purpose repos
      git clone http://github.com/DUNE-DAQ/daq-buildtools -b develop
      cd daq-buildtools
      git checkout 2cc2f818  # New Tag on 26-Jul
      ```
   1. Here are the steps for creating the new software area:
      ```
      cd <directory_above_where_you_want_the_new_v2.8_software_area>
      source <your_general_software_area>/daq-buildtools/env.sh
      dbt-create.sh dunedaq-v2.6.0 <work_dir>
      cd <work_dir>
   1. Please note that if you are following these instructions on a computer on which the MiniDAQ has never been run before, there are several _system_ packages that may need to be installed on that computer.  These are mentioned in [this script](https://github.com/DUNE-DAQ/daq-docker/blob/develop/sl7-minimal/Dockerfile).  To check whether a particular one is already installed, you can use a command like `yum list libzstd` and check whether the package is listed under `Installed Packages`.
1. add the necessary repositories to the /sourcecode area. This step is split into two parts: the cloning of the repositories (with appropriate choices for the branches), and checkouts of particular commits. From these two, you can choose what level of latest-and-greatest code you use. Choosing the HEAD of the respective branches (Step 2.i alone) will get you the truly latest code, but this choice has the possibility of a little bit of instability. Choosing the suggested commit hashes (Steps 2.i and 2.ii) will give you recent code that has been verified to build and run. 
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
            git clone https://github.com/DUNE-DAQ/daq-cmake.git -b develop
            git clone https://github.com/DUNE-DAQ/appfwk.git -b develop
            git clone https://github.com/DUNE-DAQ/dataformats.git -b develop
            git clone https://github.com/DUNE-DAQ/dfmessages.git -b develop
            git clone https://github.com/DUNE-DAQ/dfmodules.git -b develop
            git clone https://github.com/DUNE-DAQ/dqm.git -b develop
            git clone https://github.com/DUNE-DAQ/flxlibs.git -b develop
            git clone https://github.com/DUNE-DAQ/integrationtest.git -b develop
            git clone https://github.com/DUNE-DAQ/ipm.git -b develop
            git clone https://github.com/DUNE-DAQ/nwqueueadapters.git -b develop
            git clone https://github.com/DUNE-DAQ/opmonlib.git -b develop
            git clone https://github.com/DUNE-DAQ/readout.git -b develop
            git clone https://github.com/DUNE-DAQ/timing.git -b develop
            git clone https://github.com/DUNE-DAQ/timinglibs.git -b develop
            git clone https://github.com/DUNE-DAQ/trigger.git -b develop
            git clone https://github.com/DUNE-DAQ/triggeralgs.git -b develop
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
            cd daq-cmake; git checkout 48ffb173; cd ..
            cd appfwk; git checkout a258ed46; cd ..
            cd dataformats; git checkout 8ce2f7a0; cd ..
            cd dfmessages; git checkout c3431b4d; cd ..
            cd dfmodules; git checkout 67a420a53; cd ..
            cd dqm; git checkout 929a4023b; cd ..
            cd flxlibs; git checkout eab1018a; cd ..
            cd integrationtest; git checkout edb2e90ef2; cd ..
            cd ipm; git checkout 17ff2b50; cd ..
            cd nwqueueadapters; git checkout 0f56e97a8; cd ..
            cd opmonlib; git checkout 2150758b; cd ..
            cd readout; git checkout 13928cd3; cd ..
            cd timing; git checkout e08ac693; cd ..
            cd timinglibs; git checkout 953d7f5a; cd ..
            cd trigger; git checkout ae24612eb; cd ..
            cd triggeralgs; git checkout cc5bc1bc; cd ..
            cd minidaqapp; git checkout d15da1f0; cd ..
            cd ..
        fi
        ```
1. Update the order in which packages are built; setup the work environment; update the version of _nanorc_; add the _integrationtest_ package to the python virtual environment; and build the software (some of these will be 'no-op's when using the nightly base build)
   ```
   sed -i 's/"dfmessages" "dfmodules" "readout" "flxlibs" "trigemu"/"dfmessages" "trigemu"/' sourcecode/dbt-build-order.cmake
   sed -i 's/"trigger" "influxopmon"/"trigger" "readout" "flxlibs" "dfmodules" "influxopmon"/' sourcecode/dbt-build-order.cmake
   dbt-workarea-env
   pip install -U https://github.com/DUNE-DAQ/nanorc/archive/develop.zip
   cd sourcecode/integrationtest ; pip install . ; cd ../../
   dbt-build.sh
   ```
1. download a raw data file ([CERNBox link](https://cernbox.cern.ch/index.php/s/VAqNtn7bwuQtff3/download)) and put it into ./ (if you put the data anywhere else you'll need to specify that location when you run the `confgen` scripts below).
   * e.g. `curl -o frames.bin -O https://cernbox.cern.ch/index.php/s/VAqNtn7bwuQtff3/download`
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
   * `source <your_general_software_area>/daq-buildtools/env.sh`
   * `dbt-workarea-env`
   * `dbt-build.sh`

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

### Steps for creating a software area based on a recent nightly build

Use these steps instead of #1.v and #2 above (once you have checked out the appropriate version of _daq-buildtools_ using step 1.iv):

```
cd <directory_above_where_you_want_the_new_v2.8_software_area>
source <your_general_software_area>/daq-buildtools/env.sh
dbt-create.sh -n N21-07-28 28JulWorkDir_N0728Base
cd 28JulWorkDir_N0728Base
#
cd sourcecode
#
git clone https://github.com/DUNE-DAQ/readout.git -b develop
cd readout; git checkout 13928cd3; cd ..
#
git clone https://github.com/DUNE-DAQ/dfmodules.git -b develop
cd dfmodules; git checkout 67a420a53; cd ..
#
git clone https://github.com/DUNE-DAQ/dqm.git -b develop
cd dqm; git checkout 929a4023b; cd ..
#
git clone https://github.com/DUNE-DAQ/trigger.git -b develop
cd trigger; git checkout ae24612eb; cd ..
#
git clone https://github.com/DUNE-DAQ/integrationtest.git -b develop
cd integrationtest; git checkout edb2e90ef2; cd ..
#
git clone https://github.com/DUNE-DAQ/minidaqapp.git -b develop
cd minidaqapp; git checkout d15da1f0; cd ..
#
cd ..
```
Continue with step #3 above.
