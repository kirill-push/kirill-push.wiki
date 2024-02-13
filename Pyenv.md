# Install Pyenv

## Download Pyenv script
`curl https://pyenv.run | bash`

## Add the Environment Variables Into .bashrc File
Run these commands:

`echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bashrc`

`echo 'command -v pyenv >/dev/null || export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bashrc`

`echo 'eval "$(pyenv init -)"' >> ~/.bashrc`

## Restart the Shell in Ubuntu

`exec $SHELL`

# Install Python version
## Display All Available Versions
`pyenv install --list`

## Install Specific Version of Python
`pyenv install 3.11.0`

## Display All Installed Versions of Python
`pyenv versions`

## Uninstall Any Specific Python Version
`pyenv uninstall 3.11.0`

