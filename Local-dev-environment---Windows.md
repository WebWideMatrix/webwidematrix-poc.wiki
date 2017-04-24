## Overview

To setup your local dev environment, you'll need to:
* Get the source code from GitHub
* Install Python & an IDE
* Install Meteor (Building Server & Matrix Browser)
* Install Redis for the Cache & Message Queue (Matrix Hovercraft)
* Create a Python virtual environment & install the required libraries (Matrix Hovercraft)
* Run the Building Server & configure Twitter login
* Run the Matrix Hovercraft & training course actions

## Getting the source code
* Create an account in GitHub & install Git: 
    * Follow the instructions in: https://help.github.com/articles/set-up-git/
    * Use the GitHub Desktop app
    * We recommend using SSH (not HTTPS) - you'll need to generate SSH keys
* Clone the POC repo: 
    * Open the GitHub `Git Shell` app
    * Change directory for the directory under which you'd like to clone the repo
    * Run: `git clone git@github.com:WebWideMatrix/webwidematrix-poc.git`
    * In the GitHub desktop app, add the repo you cloned (Click on `+` & choose `Add`)

## Install Python & an IDE
* We will need to install many Python libraries, some of which have many dependencies, so it will save time to install a bundle such as Anaconda that includes many of the libraries we'll need
    * Download & install Anaconda for Python 2.7 (blue button) from: https://www.continuum.io/downloads
* For IDE we recommend using [PyCharm](https://www.jetbrains.com/pycharm/), however, it isn't free (at least until we'll obtain Open-Source licenses), so you can start by installing the Atom IDE which is free
    * Download & install Atom from: https://atom.io/
    * Once you install it, you can open the project folder (the repo you've cloned earlier)


## Install Meteor
* Meteor is used for the current implementation of the Building Server & Matrix Browser
    * Download & install Meteor from: https://www.meteor.com/install
    * You may need to run the installer as Administrator
* Meteor will also install the MongoDB database that's used in the POC

## Install Redis
* Redis is an expressive in-memory key-value store, used in the POC for both cache & message-queue 
    * Download & install Redis 3.2 from: https://github.com/MSOpenTech/redis/releases
    * You may need to run the installer as Administrator
    * Add the Redis folder to your Path environment variable

## Create a Python virtual environment & install dependencies
* virtualenv is a Python library for creating an isolated Python environments, in which your code & its required libraries, in a specific version
    * Go to the POC folder (the repo that you've cloned `webwidematrix-poc`)
    * Go to the `fcs_aux` folder, in which most of the Python code is
    * Copy the `build-venv.sh` script to: `build-venv.bat`
    * Open a command prompt & run `build-venv.bat`
    * This will create a virtualenv called `fcs_venv`, in a folder with that name
    * To activate the virtualenv created, run: `fcs_venv\Scripts\activate`
    * You should see the name of the virtualenv in parans at the beginning of the command prompt
    * **HIGHLY EXTREMELY IMPORTANT NOTE**: always remember to activate your virtual environment, because otherwise you won't be using the right libraries (it will use the libraries installed on your machine, which may be of different version)

## Run the Building Server
* Add an environment variable: REDIS_CONFIGURE_KEYSPACE_NOTIFICATIONS = 1
* Open a command prompt to the repo folder `webwidematrix-poc`
* Just to make sure you have it, run `set` & look for the environment variable
* Go to the `fcs_body` folder, where most of the Meteor code is
* Run: `meteor`
* Open your browser & go to: http://localhost:3000
* Click on `Configure Twitter`
* Either configure a new Twitter app, or obtain the local dev keys from the project administrator (@dibaunaumh)
* Sign-in using Twitter

## Run the Matrix Hovercraft
* Open a command prompt to the repo folder
* Go to the `fcs_aux` folder
* Activate the virtual environment: `fcs_venv\Scripts\activate`
* Run the following servers (each in its own command prompt window):
    * Periodic events scheduler: `celery -A mies beat`
    * Hovercraft: `celery -A mies worker -l info --concurrency=4 -Q default`
    * Resident hackers: `celery -A mies worker -l info --concurrency=4 -Q life_events`
    * Training course actions: `celery -A mies worker -l info --concurrency=4 -Q actions`