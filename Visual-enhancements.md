You can perform some optional operations to further improve the visual appearance of the maps.

# Coastal lagoons
Four Italian regions (Veneto, Friuli-Venezia Giulia, Emilia-Romagna and Toscana) feature quite important coastal lagoons, among which the most famous is perhaps the one in which lies the city of Venice. In the original datasets these are not shown, resulting as solid land, but you can optionally "carve" the actual coastline for better and more accurate visual results.

_You need the datasets of the Italian regions, download them (as explained [here](https://github.com/Vonvikken/svg-maps/wiki/Source-datasets#italian-regions)) if you already didn't._

To perform these changes, simply execute the script [`cut_lagoons.sh`](https://github.com/Vonvikken/svg-maps/blob/master/scripts/cut_lagoons.sh). It will download the coastlines and will change the dataset files for the aforementioned regions (you might want to backup them before, because they will be permanently changed).

You can see below a comparison of the province of Venice without (_left_) and with (_right_) the lagoon coastline:
Without lagoon             |  With lagoon
:-------------------------:|:-------------------------:
<img src="https://github.com/Vonvikken/svg-maps/blob/master/img/Venezia_no_lagoon.svg" width="500" alt="Venice without lagoon"/>|<img src="https://github.com/Vonvikken/svg-maps/blob/master/img/Venezia.svg" width="500" alt="Venice with lagoon"/>

# Lakes
You can include in the maps some of the largest Italian lakes, if they appear in the province of interest or in its surroundings, like in the following example:

Province of Varese with lakes|
:-------------------------:|
<img src="https://github.com/Vonvikken/svg-maps/blob/master/img/Varese_lakes.svg" height="500" alt="Province of Varese with lakes"/>|

Just execute the script [`download_lakes.sh`](https://github.com/Vonvikken/svg-maps/blob/master/scripts/download_lakes.sh): it will download the dataset with the 20 largest Italian lakes and put it in the data directory, into a file called `water/lakes.geojson`. 

When generating a map, if there are any lakes in the territory of the province or in its surroundings they will be automatically included. If you don't want this feature, simply delete or rename the aforementioned file.