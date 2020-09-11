# `cadet pull`

Import a Pantheon project database and files from into a local MAMP instance.


## Initial Installation

### [Install MAMP](https://www.mamp.info/en/downloads/)

_**Ensure MAMP is running!!**_

If you receive an error along the lines of "`DROP TABLES` failed", your MAMP server is not turned on. Start your server and try again.


### [Install Terminus](https://pantheon.io/docs/terminus/install/)

In Terminal, run:

```
$ cd ~

$ curl -O https://raw.githubusercontent.com/pantheon-systems/terminus-installer/master/builds/installer.phar && php installer.phar install
```

If you do not have a Pantheon Machine token, [generate one](https://dashboard.pantheon.io/login?destination=%2Fuser#account/tokens/create/terminus/). *Copy the machine token to your clipboard*

Authenticate Terminus in Terminal:

```
$ terminus auth:login --machine-token=[MACHINE_TOKEN_VALUE]
```

Additionally, [generate and/or add an SSH key](https://pantheon.io/docs/ssh-keys/). This will allow you to easily pull files from a site.


## New Project Installation

Run `cadet pull --init` in the projects root directory (same directory as `.projectconfig.js`). This will ask a series of questions and complete configuration.


## Usage


`cadet pull [--init] [--force] [-f] [--exclude=EXAMPLE/FILE/PATH]`



`cadet pull --init`

- The init flag initializes configuration setup. Run this when starting a new project.
- Data is written to `.cadet/local-db.json` and `.cadet/panthCreds.json` if you need to update in the future.

`cadet pull`

- After running this command, you will be given a series of prompts: 
  - Select the Pantheon environment you wish to pull from (use up down arrows, enter to select)
  - Enter `Y` or `N` if you wish to pull the database
    - by default, this will pull a backup created within the past X minutes, where X is the value for `bac_exp` in `.cadet/local-db.json`
  - Enter `Y` or `N` if you wish to pull files


`cadet pull --force` or `cadet pull -f`

- The `--force` or `-f` flags will force a new database backup to be created and then downloaded, overriding the time based check from `bac_exp` in `.cadet/local-db.json`


`cadet pull --exclude=EXAMPLE/FILE/PATH`

- You can pass directories or other rsync `exclude` parameters with the `--exclude=` argument. Separate excludes with a comma:

```
$ cadet pull --exclude=example/path/to/dir
$ cadet pull --exclude=example/path/to/dir,another/path
```
