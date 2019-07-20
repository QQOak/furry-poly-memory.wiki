# Package Management
The following has been done on the Raspian 2019-07-10 build.


## pip 3

to check the version of pip on your distribution, 

```
$ pip3 -V
pip 18.1 from /usr/lib/python3/dist-packages/pip (python 3.7)
```

In this case, pip3 18.1 was already installed in the Raspberry Pi image.

# Virtual Environment

## Install virtualenv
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

There was an error message (red in original output) about the PATH.  We can confirm the installation failed with

```
$ virtualenv --version
bash: virtualenv: command not found
```

It's unfortunate but we can correct this by uninstalling virtualenv as a user and reinstalling it globally with sudo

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

no message this time, we're good to go.  Check with
```
$ virtualenv --version
16.6.1
```


## (DEPRICATED, DO THIS FROM VIRTUALENVWRAPPER) Create virtual environment
I'm using a ~/Projects folder for all my projects, makes sense to create a virtual environment folder in there as well.
```
$ mkdir virtualenvs
$ cd virtualenvs
$ virtualenvs furry-poly-memory
Using base prefix '/usr'
New python executable in /home/pi/Projects/virtualenvs/furry-poly-memory/bin/python3
Also creating executable in /home/pi/Projects/virtualenvs/furry-poly-memory/bin/python
Installing setuptools, pip, wheel...
done.
```


test the virtual environment
```
$. furry-poly-memory/bin/activate
(furry-poly-memory) $
```
Note that the name of the virtual environment is now written in the shell prompt.

Deactivate the virtual environment with `deactivate`


## Depdendencies
Create a list of dependencies:
**Make sure you do this each time to you install a package.**
```
python3 -m pip freeze > requirements.txt
```

Install or update these dependencies in your environment
```
python3 -m pip install -r requirements.txt
```

## venv
STOP PRESS.
Just found out about venv.  Works with python 3.3 out of the box.
TODO:
Test this next time i build from scratch
```
$python3 -m venv furry-poly-memory
```

## VirtualEnvWrapper

Install virtualenvwrapper from pip3
```
sudo pip3 install virtualenvwrapper
```


add `source /usr/local/bin/virtualenvwrapper.sh` to your shell startup file


# Game Controler 
## PyGame