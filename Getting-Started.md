# Overview

This page describes how to install all the required software to run CaeNDR locally.

NOTE: This project was developed on MacOS, and as such this documentation will focus on Mac.


# Credentials

## GCP Credentials

Ask in MS teams for the DevOps service-account json file. Create a local folder under your home directory named `~/.gcp` and copy the service account json file to that folder.
```bash
$ mkdir ~/.gcp
open -a Finder ~/.gcp 
```
The last line should open MacOS Finder on the `~/.gcp/` folder. Drop the `.json` service account file there. 


## Software / App Downloads

A list of applications used for development, along with download & app-specific setup instructions.

### Visual Studio Code

- Download from https://code.visualstudio.com/
- Install the following extension(s):
  - "Python" (should have 96M downloads)

### Docker

- Download from https://docs.docker.com/get-started/get-docker/


# MacOS / Linux Requirements

## Homebrew

1.  Install Homebrew using cURL on the command line:
    ```bash
    cd $HOME
    mkdir homebrew && curl -L https://github.com/Homebrew/brew/tarball/master | tar xz --strip 1 -C homebrew
    ```

2.  Find out which shell you are using: 
    ```bash
    echo $SHELL
    ```
    If you see "bash" then update the `~/.bash_profile` in the next step. If you see `zsh` as your shell, then update the file `~/.zprofile`

3.  Add this line to the bottom of your file `~/.bash_profile`, or `.zprofile`, as determined in the previous step:
    ```bash
    export PATH=$HOME/homebrew/bin:$PATH
    ```


# Configuration

## Configure Terminal to use `x86_64`

This appears to be a holdover from a (much) earlier stage of the project, and may or may not be relevant on modern devices. If your terminal puts out the correct result for the final step, you may be able to skip this.

1. Open Finder on your Mac
2. Navigate to `Applications/Utilities/Terminal.app`
3. Right-click "GetInfo"
4. Enable the checkbox "Open with Rosetta"
5. Close and reopen the Terminal app
6. Inside Terminal, type:
    ```bash
    arch
    ```
    Expected result:
    ```bash
    i386
    ```


## Install Dependencies with Homebrew

Make sure to install Homebrew on your machine (instructions above).

```
arch -x86_64 brew  update
arch -x86_64 brew install pyenv OpenSSL readline gettext xz
```

Edit your `~/.bash_profile` and add this to the bottom of the file. If the file `~/.bash_profile` doesn't exist, check if you are using a different shell (eg: zsh, etc); in that case, you might need to edit the file `~/.zshrc` or `~/.zprofile` instead.

```
# if using bash, do 
nano ~/.bash_profile
# if using zsh then 
nano ~/.zprofile

export PATH=$HOME/.pyenv/bin:$PATH
eval "$(pyenv init --path)"
eval "$(pyenv init -)"

# if using bash, do 
source ~/.bash_profile
# if using zsh then 
source ~/.zprofile

pyenv install 3.7.12
pyenv global 3.7.12
pip install virtualenv
``` 

Expected Outputs:
```
$ python -V
Python 3.7.12

$ virtualenv --version
virtualenv 20.13.0 from /Users/rbv218/.pyenv/versions/3.7.12/lib/python3.7/site-packages/virtualenv/__init__.py
```



# Dependencies
    - Linux: install "make"

    - Requirements (make configure)
- Troubleshooting