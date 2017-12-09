# Installing CANToolz from GitHub

>CANToolz uses Python 3. Make sure your Python version is compatible.
>If you wish to use Python 2, you can still download the 2-year old release for Python 2.7: https://github.com/eik00d/CANToolz/tree/Python_2.7_last_release

## Unix/Mac

1. Clone the repository from GitHub
```bash
$ git clone https://github.com/CANToolz/CANToolz.git
$ cd CANToolz
```
2. Run the `setup.py` script
```bash
$ python3 setup.py install
```
3. Run `cantoolz`
```bash
$ cantoolz -h
usage: cantoolz [options]

optional arguments:
  -h, --help            show this help message and exit
  --config CONFIG, -c CONFIG
                        Load config from file
  --gui GUI, -g GUI     GUI mode, c - console or w - web
  --host HOST           Host for the web interface
  --port PORT, -p PORT  Port for web interface
```

## Windows

1. Make sure to install Python 3: https://www.python.org/downloads/
```winbatch
C:\Users\win>python -V
Python 3.6.0
```

2. We recommend installing `pip` for easy dependency-management: https://pip.pypa.io/en/stable/installing/
```winbatch
C:\Users\win7re>python get-pip.py
Requirement already up-to-date: pip in c:\users\win\appdata\local\programs\python\python36\lib\site-packages
Collecting wheel
  Downloading wheel-0.30.0-py2.py3-none-any.whl (49kB)
    100% |████████████████████████████████| 51kB 819kB/s
Installing collected packages: wheel
Successfully installed wheel-0.30.0
```
3. You might need to download Microsoft Visual C++ for `pip` to successfully install `numpy`, one of CANToolz' dependency (might require a restart): http://landinghub.visualstudio.com/visual-cpp-build-tools
4. If `git` is not available on your system, you can download the ZIP archive from the release page: https://github.com/CANToolz/CANToolz/releases
5. Once the repository is cloned or the archive is extracted, run the `setup.py` script as follow:
```winbatch
C:\Users\win\CANToolz>python setup.py install
# [ . . . ]
Adding CANToolz 3.7.0 to easy-install.pth file
Installing cantoolz-script.py script to C:\Users\win\AppData\Local\Programs\Python\Python36\Scripts
Installing cantoolz.exe script to C:\Users\win\AppData\Local\Programs\Python\Python36\Scripts
# [ . . . ]

Using c:\users\win\appdata\local\programs\python\python36\lib\site-packages\bitstring-3.1.5-py3.6.egg
Finished processing dependencies for CANToolz==3.7.0
```
6. If necessary, update your `PATH` environment variable to include the Python `Scripts` folder. Using the example above, you would need to add `C:\Users\win\AppData\Local\Programs\Python\Python36\Scripts`
7. Run `cantoolz`
```winbatch
C:\Users\win\CANToolz>cantoolz -h
usage: cantoolz [options]

optional arguments:
  -h, --help            show this help message and exit
  --config CONFIG, -c CONFIG
                        Load config from file
  --modules MODULES, -m MODULES
                        Path to custom modules
  --list-modules        List all available modules
  --gui GUI, -g GUI     GUI mode, c - console or w - web
  --host HOST           Host for the web interface
  --port PORT, -p PORT  Port for web interface
  --log LOGLEVEL        Log level (debug, info, warning, error, critical)
```

# Configuration

It is possible to start CANToolz with a specific configuration by using the `--config` (or `-c`) option. This CLI option expects a path to the configuration file that needs to be used by CANToolz. For instance:
```bash
$ ls
can_tamper.py
$ cantoolz --config can_tamper.y
```

# Web UI

When no `--gui` (or `-g`) option is not specified, such as in our example below, CANToolz starts its web interface by default.

```bash
$ cantoolz --config can_tamper.y


   _____          _   _ _______          _
  / ____|   /\   | \ | |__   __|        | |
 | |       /  \  |  \| |  | | ___   ___ | |____
 | |      / /\ \ | . ` |  | |/ _ \ / _ \| |_  /
 | |____ / ____ \| |\  |  | | (_) | (_) | |/ /
  \_____/_/    \_\_| \_|  |_|\___/ \___/|_/___|



CANtoolz WEB started and bound to: http://localhost:4444
	To exit CTRL-C...
```

It is then possible to access the interface by opening `http://localhost:4444` in a web browser:

![CANToolz Web Interface](http://i.imgur.com/oEbds0c.png)

# CLI

It is possible to use CANToolz's command line interface (CLI) instead of its web UI with the `--gui` option:
```bash
$ cantoolz --gui cli --config examples/a/can_tamper.py


   _____          _   _ _______          _
  / ____|   /\   | \ | |__   __|        | |
 | |       /  \  |  \| |  | | ___   ___ | |____
 | |      / /\ \ | . ` |  | |/ _ \ / _ \| |_  /
 | |____ / ____ \| |\  |  | | (_) | (_) | |/ /
  \_____/_/    \_\_| \_|  |_|\___/ \___/|_/___|



CANToolz prompt.   Type help or ? to list commands.

>> 
```