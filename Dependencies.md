# Package Management
## pip 3

to check the version of pip on your distribution, 

```
$ pip -V
pip 18.1 from /usr/lib/python3/dist-packages/pip (python 3.7)
```

In this case, pip3 18.1 was already installed as part of Raspian June 2019

# Virtual Environment

## VirtualEnv
Install virtualenv
```
$ python3 -m pip install virtualenv
Looking in indexes: https://pypi.org/simple, https://www.piwheels.org/simple
Collecting virtualenv
  .....
Installing collected packages: virtualenv
  The script virtualenv is installed on '/home/pi/.local/bin' which is not on PATH
  Consider adding this directory to PATH or, if you prefer to suppress this warning, use --no-warn-script-location.
Successfully installed virtualenv-16.6.1
```

There was an error message (red in original output) about the PATH. It's unfortunate but we can correct this by uninstalling virtualenv as a user and reinstalling it globally with sudo

```
$python3 -m pip uninstall virtualenv
Uninstalling virtualenv-16.6.1
  Would remove
  .....
Proceed(y/n)? y
  Successfully uninstalled virtualenv-16.6.1
```
have another go as sudo:
```
$sudo python3 -m pip install virtualenv
Looking in indexes: https://pypi.org/simple, https://www.piwheels.org/simple
Collecting virtualenv
  .....
Installing collected packages: virtualenv
Successfully installed virtualenv-16.6.1
```

no message this time, we're good to go.

## VirtualEnvWrapper


# Game Controler 
## PyGame