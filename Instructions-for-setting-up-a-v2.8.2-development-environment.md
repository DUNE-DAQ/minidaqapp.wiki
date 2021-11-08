### Instructions for setting up a v2.8.2 software area
08-Nov-2021 - Work in progress (the following steps have been verified to work)

[Here are some reference links: [Dataformats Migration](https://docs.google.com/spreadsheets/d/1pra58aOcQB23G1zoG-FujuYmdFb2YiAqsxFJCJcx3XA), [v2.8.2 tag collector](https://docs.google.com/spreadsheets/d/1yPNWi11mpVNB_TaaNvQZuzVSt3k9S34a1sUFM_WBHfk/edit#gid=255871091)]

1. create a new software area based on the 05-Nov nightly build (see step 1.iv for the exact `dbt-create` command to use)
   1. The steps for this are based on the [latest instructions for daq-buildtools](https://dune-daq-sw.readthedocs.io/en/latest/packages/daq-buildtools)
   1. As always, you should verify that your computer has access to _/cvmfs/dunedaq.opensciencegrid.org_
   1. If you are using one of the _np04daq_ computers, enable the web proxy:
      ```
      source ~np04daq/bin/web_proxy.sh
      ```
   1. Here are the steps for creating the new software area:
      ```
      cd <directory_above_where_you_want_the_new_v2.8.2_software_area>
      source /cvmfs/dunedaq.opensciencegrid.org/setup_dunedaq.sh
      setup_dbt dunedaq-v2.8.1
      dbt-create.sh -c -n N21-11-05 <work_dir>
      cd <work_dir>
      ```
1. add the necessary repositories to the /sourcecode area. (The following list has repos that have changed today.  You can choose to include different ones, of course.)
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
       git clone https://github.com/DUNE-DAQ/daqdataformats.git -b develop
       git clone https://github.com/DUNE-DAQ/detdataformats.git -b bugfix/size_in_uInts_multiple_defs
       git clone https://github.com/DUNE-DAQ/detchannelmaps.git -b develop
       git clone https://github.com/DUNE-DAQ/dfmessages.git -b patch/2.8.2
       git clone https://github.com/DUNE-DAQ/trigemu.git -b patch/2.8.2
       git clone https://github.com/DUNE-DAQ/triggeralgs.git -b patch/2.8.2
       git clone https://github.com/DUNE-DAQ/trigger.git -b patch/2.8.2
       git clone https://github.com/DUNE-DAQ/readout.git -b patch/2.8.2
       git clone https://github.com/DUNE-DAQ/dfmodules.git -b patch/2.8.2
       git clone https://github.com/DUNE-DAQ/flxlibs.git -b patch/2.8.2
       git clone https://github.com/DUNE-DAQ/lbrulibs.git -b patch/2.8.2
       git clone https://github.com/DUNE-DAQ/sspmodules.git -b patch/2.8.2
       git clone https://github.com/DUNE-DAQ/wibmod.git -b develop
       git clone https://github.com/DUNE-DAQ/minidaqapp.git -b patch/2.8.2
       git clone https://github.com/DUNE-DAQ/dqm.git -b patch/2.8.2
       git clone https://github.com/DUNE-DAQ/appfwk.git -b patch/v2.8.2
       git clone https://github.com/DUNE-DAQ/influxopmon.git -b patch/v2.8.2
       git clone https://github.com/DUNE-DAQ/opmonlib.git -b patch/v2.8.2
       git clone https://github.com/DUNE-DAQ/timinglibs.git -b patch/v2.8.2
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
   * `setup_dbt dunedaq-v2.8.1`
   * `dbt-workarea-env`
   * `dbt-build.sh`  # if needed


### Backup - here are the steps that we used for most of the day on Wednesday, 03-Nov

1. create a new software area based on the 03-Nov nightly build (see step 1.iv for the exact `dbt-create` command to use)
   1. The steps for this are based on the [latest instructions for daq-buildtools](https://dune-daq-sw.readthedocs.io/en/latest/packages/daq-buildtools)
   1. As always, you should verify that your computer has access to _/cvmfs/dunedaq.opensciencegrid.org_
   1. If you are using one of the _np04daq_ computers, enable the web proxy:
      ```
      source ~np04daq/bin/web_proxy.sh
      ```
   1. Here are the steps for creating the new software area:
      ```
      cd <directory_above_where_you_want_the_new_v2.8.2_software_area>
      source /cvmfs/dunedaq.opensciencegrid.org/setup_dunedaq.sh
      setup_dbt dunedaq-v2.8.1
      dbt-create.sh -n N21-11-03 <work_dir>
      cd <work_dir>
      ```
1. add the necessary repositories to the /sourcecode area.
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
       git clone https://github.com/DUNE-DAQ/daqdataformats.git -b develop
       git clone https://github.com/DUNE-DAQ/detdataformats.git -b develop
       git clone https://github.com/DUNE-DAQ/detchannelmaps.git -b develop
       git clone https://github.com/DUNE-DAQ/dfmessages.git -b patch/2.8.2
       git clone https://github.com/DUNE-DAQ/trigemu.git -b patch/2.8.2
       git clone https://github.com/DUNE-DAQ/triggeralgs.git -b patch/2.8.2
       git clone https://github.com/DUNE-DAQ/trigger.git -b patch/2.8.2
       git clone https://github.com/DUNE-DAQ/readout.git -b patch/2.8.2
       git clone https://github.com/DUNE-DAQ/dfmodules.git -b patch/2.8.2
       git clone https://github.com/DUNE-DAQ/flxlibs.git -b patch/2.8.2
       git clone https://github.com/DUNE-DAQ/lbrulibs.git -b patch/2.8.2
       git clone https://github.com/DUNE-DAQ/sspmodules.git -b patch/2.8.2
       git clone https://github.com/DUNE-DAQ/minidaqapp.git -b patch/2.8.2
       git clone https://github.com/DUNE-DAQ/dqm.git -b patch/2.8.2
       git clone https://github.com/DUNE-DAQ/appfwk.git -b patch/v2.8.2
       cd ..
   fi
   ```
1. Edit `dbt-settings` to remove _dataformats_, and edit `sourcecode/dbt-build-order.cmake` to replace _dataformats_ with the three new packages
   ```
   cp -p dbt-settings dbt-settings.orig
   sed -i '/dataformats/d' dbt-settings
   cp -p sourcecode/dbt-build-order.cmake sourcecode/dbt-build-order.cmake.orig
   sed -i 's/"dataformats"/"daqdataformats" "detdataformats" "detchannelmaps"/' sourcecode/dbt-build-order.cmake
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
   * `setup_dbt dunedaq-v2.8.1`
   * `dbt-workarea-env`
   * `dbt-build.sh`  # if needed
