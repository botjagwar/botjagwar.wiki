# Welcome
Welcome on the `botjagwar` project! In this wiki, you'll find documentation and information on the wiki bot that is currently working on the Malagasy Wiktionary.

# [Backstory](https://github.com/radomd92/botjagwar/wiki/Backstory)
The Botjagwar is a project whose name was derived from [my own username](https://mg.wikipedia.org/wiki/Mpikambana:Jagwar) on Wikimedia projects. Tired of making repetitive manual changes on Wikipedia that was also beginning to inflict repetitive strain injuries due to prolonged work on an inappropriate keyboard, I had decided to ease my life a little bit by writing software to do some work for me.

# Getting started

## Configuring Pywikibot
Pywikibot configuration is simple. Please create [user-config.py](https://www.mediawiki.org/wiki/Manual:Pywikibot/user-config.py) in the Pywikibot manual for more information.

## Configuring PostgreSQL Database
This could in theory work for any database. Here the PostgreSQL step is detailed.

- [Install PostgreSQL](https://www.postgresql.org/docs/9.3/tutorial-install.html) ([Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-18-04)) ([Debian](https://linuxize.com/post/how-to-install-postgresql-on-debian-9/)) ([Fedora](https://computingforgeeks.com/how-to-install-postgresql-on-fedora/))

- Set up your RDBMS with a `botjagwar` database
- Set up the credentials to connect `botjagwar` database, with enough space. 20 GB are recommended if you plan to import the English and French and Malagasy Wiktionaries for which parsers are currently implemented.

## Installing
### Linux
- Clone the git repository at [https://github.com/radomd92/botjagwar.git](https://github.com/radomd92/botjagwar.git)
- Go to the repository created and perform `make install`

## Checking if it works 
### Linux 
- Check if `/opt/botjagwar` exists

PostgreSQL database should serve on 5432 if you have left the defaults.
Once you are done setting the database, change `/opt/botjagwar/conf/config.ini`:
- `database_uri=postgresql://username:password@localhost:5432/botjagwar`

- Launch `wiktionary_irc` with `python3 /opt/botjagwar/wiktionary_irc.py`
- `wiktionary_irc` should connect to #fr.wiktionary and #en.wiktionary channels on irc.wikimedia.org
- Launch `entry_processor` with `python3 /opt/botjagwar/entry_processor.py`
- `entry_processor` should serve on port 8003
- Launch `dictionary_service` with `python3 /opt/botjagwar/dictionary_service.py`
- `dictionary_service` should serve on port 8001

## Configuring frontend (PostgreSQL database only)

The frontend stack consists of [nginx](https://www.nginx.com/) HTTP server together with [PostgREST](https://github.com/PostgREST) (generic API endpoints for _any_ Postgres database). Please check out the projects' pages for more details.

For frontend configuration, check directly on [frontend repository](https://github.com/radomd92/botjagwar-frontend)

## Initialising your database

### Importing existing data
This steps does not require you to set up the front-end.

- Run backend script `dictionary_service`, which should serve on 8001

Database schema should initialise automatically given correct credentials and rights.
To populate your database with actual entries from either the French or the English Wiktionary, you need to download the latest Wiktionary dump, decompress the XML file contained therein and provide that file in [import_wiktionary](https://github.com/radomd92/botjagwar/blob/dev/import_wiktionary.py). 

#### Example for English Wiktionary import
- Ensure dictionary_service.py is running and serving port 8001.
- Download the most recent English Wiktionary XML compressed dump at [http://dumps.wikimedia.org/enwiktionary](http://dumps.wikimedia.org/enwiktionary)
- Decompress that dump to some path
- In [import_wiktionary](https://github.com/radomd92/botjagwar/blob/dev/import_wiktionary.py), provide the absolute path to the decompressed XML file
- Run `python3 import_dictionary.py`
- Wait for completion 
Import should take some time. For the benchmark, importing the English Wiktionary takes approximately 2 days to complete.

## Handle your services with `supervisor`

The steps below are to be done manually at the moment.
- Install supervisor: `apt-get install supervisor`
- Copy the contents of the `supervisor-botjagwar.conf` inside the file `/etc/supervisor/supervisord.conf`
- Have the instance reload the configuration. This will restart all services handled by supervisor.

Please not that the configuration also includes the configuration for the frontend. It you haven't deployed it, it is fine as it won't keep the other services from running.