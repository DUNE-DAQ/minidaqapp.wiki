## Setting up a work area for python-based configuration test

Cut 'n paste instructions
```sh
git clone https://github.com/DUNE-DAQ/daq-buildtools.git -b dunedaq-v2.1.0
git clone https://github.com/DUNE-DAQ/daq-release.git -b thea/prep-dunedaq-v2.2.0
source daq-buildtools/dbt-setup-env.sh
mkdir pywork
cd pywork
dbt-create.sh -r ../daq-release/configs/ dunedaq-v2.2.0-pytest
cd sourcecode/
git clone https://github.com/DUNE-DAQ/appfwk.git -b thea/python-confgen
git clone https://github.com/DUNE-DAQ/dataformats.git -b v1.0.0
git clone https://github.com/DUNE-DAQ/dfmessages.git -b v1.0.0
git clone https://github.com/DUNE-DAQ/dfmodules.git -b thea/python-confgen
git clone https://github.com/DUNE-DAQ/trigemu.git -b v1.0.0
git clone https://github.com/DUNE-DAQ/readout.git -b thea/python-confgen
git clone https://github.com/DUNE-DAQ/minidaqapp.git -b thea/python-confgen
dbt-setup-build-environment
dbt-build.sh
dbt-setup-runtime-environment
```