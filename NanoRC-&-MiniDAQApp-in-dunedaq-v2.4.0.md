## Prerequisites
* `daq-buildtools` `v2.3.0`:
* Ability to passwordless ssh to the localhost or other hosts in the cluster, typically using a local ssh key with no password.

Create a v2.4 work area as usual and load the runtime environment
```shell=bash
source daq-buildtools/dbt-setup-env.sh
dbt-create.sh dunedaq-v2.4.0 nanorc_test
cd nanorc_test/sourcecode
git clone https://github.com/DUNE-DAQ/minidaqapp.git -b v2.1.2
dbt-setup-build-environment
cd ..
dbt-build.sh
dbt-setup-runtime-environment
```

Generate a nanorc minidaqapp configuration with the `minidaqapp.nano_mda` module

```shell=bash
python -m minidaqapp.nanorc.mdapp_gen mda_fake
```

Options available with `-h/--help`, as usual:

```shell=bash
python -m minidaqapp.nano_mda -h

Usage: nano_mda.py [OPTIONS] [JSON_DIR]

  JSON_DIR: Json file output folder

Options:
  -n, --number-of-data-producers INTEGER
                                  [default: 2]
  -e, --emulator-mode             [default: False]
  -s, --data-rate-slowdown-factor INTEGER
                                  [default: 1]
  -r, --run-number INTEGER        [default: 333]
  -t, --trigger-rate-hz FLOAT     [default: 1.0]
  -c, --token-count INTEGER       [default: 10]
  -d, --data-file PATH            [default: ./frames.bin]
  -o, --output-path PATH          [default: .]
  --disable-data-storage          [default: False]
  -f, --use-felix                 [default: False]
  --host-rudf TEXT                  [default: localhost]
  --host-trg TEXT                 [default: localhost]
  -h, --help                      Show this message and exit.  [default:
                                  False]
```

clone the nanorc repo in `nanotest` and install the extra pip packages in the venv

```shell=bash
git clone https://github.com/DUNE-DAQ/nanorc.git -b v1.0.0
pip install -r nanorc/requirements.txt
```

**NOTE** at np04 use:
```shell=bash
source ~np04daq/bin/web_proxy.sh
pip install -r nanorc/requirements.txt --trusted-host=pypi.python.org --trusted-host=pypi.org --trusted-host=files.pythonhosted.org
```

Get `frames.bin` from CERNBOX

```shell=bash
curl https://cernbox.cern.ch/index.php/s/VAqNtn7bwuQtff3/download -o frames.bin
```

and finally ready to go!
```shell=bash
nanorc/nanorc.py mda_fake

                            Shonky RC
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃ This is an admittedly shonky RC to run DUNE-DAQ applications. ┃
│ If commanded it will do your biddings                         │
│ If trusted it will stab you in the back.                      │
│ Use it wisely!                                                │
└───────────────────────────────────────────────────────────────┘
shonky rc>
```

The rest is follows as usual: `boot`, `init`, `conf`...
`help` is available for each command.

**NOTE**:
* At `np04` the default proxy may interfere with the nanorc. It is recommended to disable it before starting the application. e.g.
  ```bash
  unset HTTP_PROXY
  unset HTTPS_PROXY
  ```