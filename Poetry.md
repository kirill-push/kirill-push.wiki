# Install poetry

## Install
`curl -sSL https://install.python-poetry.org | python3 -`

## Add to PATH

1. Open `.bashrc` file in `$HOME` directory
2. Scroll to the bottom and add `export PATH="/home/kirillpush/.local/bin:$PATH"`
3. Save and reload terminal

## Add dependencies from requirements.txt (skip comments)

`poetry add $(sed 's/#.*//' requirements.txt)`

# Usage
## Set python version for local directory
`pyenv local 3.8.8`
## Sync the version used by Poetry with the one by Pyenv
`poetry config virtualenvs.prefer-active-python true`