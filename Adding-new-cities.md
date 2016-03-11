The protocol for adding a new city is the following:

1. Find the URL to access the data.
2. Add a script to `collecting/providers` for a **provider** (not a single city).
3. Normalize the data as explained [here](https://github.com/OpenBikes/Website/blob/master/collecting/README.md).
4. Base yourself on the existing scripts, most data formats have already been scripted.
5. Check if the provider sends timestamps with the data, don't cheat with `datetime.now()`.
6. Add the city to `collecting/providers/README.md`.
7. Add the command-line to `setup/refresh_cities.sh`, base yourself on the existing ones.
8. Run the command-line.
9. Run `collect.py` for 5 minutes.
10. Run the website and check the city has been added to the home page.

## `remove.py` and `add.py`

The ``add.py`` and ``remove.py`` scripts are command-line tools for adding and removing cities from the data collection process and the website visualization. The ``setup/refresh_cities.sh`` script adds all the cities possible.

- ``python3 manage.py add <provider> <city> <city_real_name> <city_owm_name> <country> <country_real_name> <predict>``
- ``python3 manage.py remove <provider> <city> <country>``

`<city>` is the name used by the attached data provider.  `<country>` is a database identifier, the convention is to put it in English. `<city_owm_name>` is a name which [OpenWeatherMap](http://openweathermap.org/find?q=amiens) can identify.