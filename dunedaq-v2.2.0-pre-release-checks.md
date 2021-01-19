## MiniDAQ app python-based configuration smoke test

### Context
An example for python basis DAQ application configuration generation configuration is available in `minidaqapp`, in the `thea/python-confgen` branch.
It consists of the `minidaqapp.confgen` module (`python/minidaqapp/confgen.py`) and the CLI script (`scripts/minidaqapp-confgen.py`) that invokes `the minidaqapp.confgen.generate` function.

`minidaqapp.confgen.generate` exposes the same arguments of its jsonnet counterpart: 
```
def generate(
        NUMBER_OF_DATA_PRODUCERS=2,          
        DATA_RATE_SLOWDOWN_FACTOR = 10,
        RUN_NUMBER = 333, 
        TRIGGER_RATE_HZ = 1.0,
        DATA_FILE="./frames.bin",
        OUTPUT_PATH=".",
    )
```
###  Setting up a work area for python-based configuration test

Minimal cut & paste instructions for your convenience:
```sh
git clone https://github.com/DUNE-DAQ/daq-buildtools.git -b develop
git clone https://github.com/DUNE-DAQ/daq-release.git -b thea/prep-dunedaq-v2.2.0
source daq-buildtools/dbt-setup-env.sh
mkdir pywork
cd pywork
dbt-create.sh -r ../daq-release/configs/ dunedaq-v2.2.0-prep
dbt-setup-build-environment
cd sourcecode/
git clone https://github.com/DUNE-DAQ/daq-cmake -b develop
git clone https://github.com/DUNE-DAQ/cmdlib -b v1.0.2
git clone https://github.com/DUNE-DAQ/appfwk.git -b thea/python-confgen
git clone https://github.com/DUNE-DAQ/dataformats.git -b v1.0.0
git clone https://github.com/DUNE-DAQ/dfmessages.git -b v1.0.0
git clone https://github.com/DUNE-DAQ/dfmodules.git -b v1.1.1
git clone https://github.com/DUNE-DAQ/trigemu.git -b v1.0.0
git clone https://github.com/DUNE-DAQ/readout.git -b thea/python-confgen
git clone https://github.com/DUNE-DAQ/minidaqapp.git -b thea/python-confgen
dbt-build.sh
dbt-setup-runtime-environment
```

### Generating a new configuration

`minidaqapp-confgen.py` provides the commandline options to change the `minidaqapp.confgen.generate` config values.  
The `-h/--help` flag is the quickest way to check the list of options when in doubt
```
> minidaqapp-confgen.py -h
Usage: minidaqapp-confgen.py [OPTIONS] [JSON_FILE]

  JSON_FILE: Input raw data file. JSON_FILE: Output json configuration file.

Options:
  -n, --number-of-data-producers INTEGER
  -s, --data-rate-slowdown-factor INTEGER
  -r, --run-number INTEGER
  -t, --trigger-rate-hz FLOAT
  -d, --data-file PATH
  -o, --output-path PATH
  -h, --help                      Show this message and exit.
```

After setting up the runtime environment `minidaqapp-confgen.py` is reachable via `PATH`, e.g.

```
minidaqapp-confgen.py my_minidaq_config.json
```
### Summary of changes to minidaqapp repositories
- `appfwk`: added `StartParams` and `EmptyParams` records.
            added `appfwk.utils` utility functions.
- **FIXED** `dfmodules`: minor issue with empty string records. 
   ```
   s.field("file_index_prefix", self.fnprefix, "", doc="Prefix for the file index part of the filename"),
   ```
   Issue reported to Brett and fixed.
- `readout`: `DataLinkHandler`'s and `FakeCardReader`'s `Str` type was defined as a string matching the `string` pattern.
- `minidaqapp`: added cli script and confgen module.


### Additional information
- `minidaqapp.confgen` imports the queue and module specifications from schema files using `moo.otypes.load_types`. The search path for schema files is set as part of the runtime environment. It includes daq ups packages as local packages (from `build/<package_name>/schema/`). Therefore `dbt-build.sh` must be run before any local changes can be picked up. The same applies to python modules.
