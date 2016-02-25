# Installation guide

Refer to the [`setup.sh`](https://github.com/OpenBikes/Website/blob/master/setup/setup.sh) script for installation procedures.

## Adding and removing cities

The ``add.py`` and ``remove.py`` scripts are command-line tools for adding and removing cities from the data collection process and the website visualization. The ``setup/refresh_cities.sh`` script adds all the cities possible. More details can be found [here](lib/providers/README.md).

- ``python3 manage.py add <provider> <city> <city_real_name> <country> <country_real_name> <predict>``
- ``python3 manage.py remove <provider> <city> <city_real_name> <country> <country_real_name> <predict>``

Whatever you do, run ``setup/refresh_cities.sh`` from the root if you want things to work.

## GitHub management

``cd /var/www`` before anything.

- Fresh install with
```sh
sudo git clone https://github.com/OpenBikes/Website
sudo mv Website/ OpenBikes/
sudo chmod 777 -R OpenBikes/
```
- Update with
```sh
cd OpenBikes
git reset --hard
git pull origin master
sudo chmod 777 -R *
```

## Task management

The task management is done with [Celery](http://www.celeryproject.org/). The tasks are defined in `tasks.py` and Celery is configured in `celery_config.py`.

Celery is launched in the background with [supervisord](http://supervisord.org/). The management commands are `sudo supervisorctl {start|stop|restart|status} openbikes`.


## Website management

- Start with
```sh
sudo a2ensite OpenBikes
service apache2 reload
```
- Stop with
```sh
sudo a2dissite OpenBikes
service apache2 reload
```