The protocol for adding a new city is the following:

1. Find the URL to access the data.
2. Add a script to `collecting/providers` for a **provider** (not a single city).
3. Base yourself on the existing scripts, most data formats have already been scripted.
4. Check if the provider sends timestamps with the data, don't cheat with `datetime.now()`.
5. Add the city to `collecting/providers/README.md`.
6. Add the command-line to `setup/refresh_cities.sh`, base yourself on the existing ones.
7. Run the command-line.
8. Run `collect.py` for 5 minutes.
9. Run the website and check the city has been added to the home page.