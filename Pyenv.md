## Install

`curl https://pyenv.run | bash`

## Add the Environment Variables Into .bashrc File
Run these commands:

`echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bashrc`

`echo 'command -v pyenv >/dev/null || export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bashrc`

`echo 'eval "$(pyenv init -)"' >> ~/.bashrc`

## Restart the Shell in Ubuntu

`exec $SHELL`
