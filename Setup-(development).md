Whatever you do, run ``refresh_cities.sh`` from the root if you want things to work. Then you will be able to run ``collect.py`` and ``serve.py``. You also have to add a ``keys.json`` file in the ``config/`` folder for the various APIs, the required keys and the links to get them are the following:

	{
		"google-directions": https://mapzen.com/projects/valhalla,
		"google-elevation": https://developers.google.com/maps/documentation/elevation/intro,
		"google-distance": https://www.mapbox.com/developers/api/distance/,
		"jcdecaux": https://developer.jcdecaux.com/#/opendata/vls?page=getstarted,
		"keolis": https://data.keolis-rennes.com/fr/accueil.html,
		"lacub": http://data.bordeaux-metropole.fr/apicub
	}

If your Google Developers account is properly setup you'll only require one API key for all Google API services.

## Linux

- [Install MongoDB](http://docs.mongodb.org/master/administration/install-on-linux/).
- [Install RabbitMQ](https://www.rabbitmq.com/install-debian.html)
- Install Python3 if you do not have it. You can install the necessary libraries with the system's Python but this is never recommended. You have two more secure options:
	- With a [virtual environment](http://docs.python-guide.org/en/latest/dev/virtualenvs/) which will create a folder containing a Python interpreter which you can "activate" to avoid using the system's Python interpreter:
		- ``pip3 install virtualenv``
		- ``virtualenv venv``
		- ``source venv/bin/activate``
	- With [Anaconda](https://store.continuum.io/cshop/anaconda/), which acts as a big virtual environment containing everything. Once it is [installed](http://docs.continuum.io/anaconda/install) the Python commands such as ``pip` in the shell will be linked to Anaconda's Python interpreter
- ``pip install -r requirements.txt`` for installing the Python libraries.
- ``./setup/refresh_cities.sh`` for adding the cities to the geographical database and generating necessary files for the website.

## Mac

- Installing MongoDB with Brew is recommended, however it's a bit complicated to figure out how to make it work properly:
	- ``brew update``
	- ``brew install mongodb``
	- ``sudo mkdir -p /data/db``
	- ``sudo chown <USERNAME> /data/db``
	- ``ln -sfv /usr/local/opt/mongodb/*.plist ~/Library/LaunchAgents``
	- ``launchctl load ~/Library/LaunchAgents/homebrew.mxcl.mongodb.plist``
	- Just to make sure reboot your computer.
- Install RabbitMQ:
	- `brew install rabbitmq`
	- Add `export PATH=$PATH:/usr/local/sbin` to `~/.bash_profile`
	- `source ~/.bash_profile` to refresh `~/.bash_profile`.
	- Run the RabbitMQ server with `rabbitmq-server -detached`
- Install Python3 if you do not have it. You can install the necessary libraries with the system's Python but this is never recommended. You have two more secure options:
	- With a [virtual environment](http://docs.python-guide.org/en/latest/dev/virtualenvs/) which will create a folder containing a Python interpreter which you can "activate" to avoid using the system's Python interpreter:
		- ``pip3 install virtualenv``
		- ``virtualenv venv``
		- ``source venv/bin/activate``
	- With [Anaconda](https://store.continuum.io/cshop/anaconda/), which acts as a big virtual environment containing everything. Once it is [installed](http://docs.continuum.io/anaconda/install) the Python commands such as ``pip` in the shell will be linked to Anaconda's Python interpreter
- ``pip install -r requirements.txt`` for installing the Python libraries.
- ``./setup/refresh_cities.sh`` for adding the cities to the geographical database and generating necessary files for the website.

## Windows

To do.