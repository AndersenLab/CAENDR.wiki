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


# Dependencies
    - Linux: install "make"
    - Set terminal
    - Dependencies
    - Requirements (make configure)
- Troubleshooting