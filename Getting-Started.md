# Overview

This page describes how to install all the required software to run CaeNDR locally.

# Credentials

## GCP Credentials

Ask in MS teams for the DevOps service-account json file. Create a local folder under your home directory named `~/.gcp` and copy the service account json file to that folder.
```
$ mkdir ~/.gcp
open -a Finder ~/.gcp 
```
The last line should open MacOS Finder on the `~/.gcp/` folder. Drop the `.json` service account file there. 


## Software / App Downloads

A list of applications used for development, along with download & app-specific setup instructions.

### Visual Studio Code

Download from https://code.visualstudio.com/
Install the extension: "Python" (should have 96M downloads)

### Docker

Download from https://docs.docker.com/desktop/install/mac-install/


# MacOS / Linux Requirements

### Homebrew

```
$ cd $HOME
$ mkdir homebrew && curl -L https://github.com/Homebrew/brew/tarball/master | tar xz --strip 1 -C homebrew
```

Find out which shell you are using: 
```
echo $SHELL
```

If you see "bash" then update the `~/.bash_profile` in the next step. If you see `zsh` as your shell, then update the file `~/.zprofile`

Add this line to the bottom of your file `~/.bash_profile`, or `.zprofile`.
```
export PATH=$HOME/homebrew/bin:$PATH
```


# Dependencies
    - Linux: install "make"
    - Set terminal
    - Dependencies
    - Requirements (make configure)
- Troubleshooting