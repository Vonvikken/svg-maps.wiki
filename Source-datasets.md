The source datasets consist in a file for each of the 20 Italian regions and one for each of the countries that share a border with Italy (France, Switzerland, Austria, Slovenia, San Marino and Vatican City). You have to download them on your local drive and perform some operations, though most of the procedures are automated via Bash scripts. The default dataset location is in the subdirectory `data` of the working directory.

# Administrative entities
## Italian regions
You can download the dataset files for Italian regions using the script [download_regions.sh](https://github.com/Vonvikken/svg-maps/blob/master/scripts/download_regions.sh). Because of the Overpass server quota system, you cannot download too much data in a short amount of time, so the script will pause for a while (default: 90 seconds) between downloads. Since there are 20 regions, it could take some time to complete.

## Foreign countries
Using the previous method for the foreign countries is difficult because the data would show the maritime boundaries instead of the coastline. A manual approach is shown below.

First, create the subdirectory `states` in the dataset directory, then go to [this site](https://osm-boundaries.com/Map) (you must authenticate with an OpenStreetMap account).
For each of the following nations:
- France
- Switzerland
- Austria
- Slovenia
- San Marino
- Vatican City

select the corresponding item in the list (for France, use the sub-item _Metropolitan France_) and click _Download_.

In the dialog that opens, set the options as below:
- Based on _Selection_
- Admin level min: _2_, max: _2_ (set both to _3_ for France)
- _Land only_
- All tags _Exclude_
- Simplify _No_

then click _Download_.

Extract the GeoJSON file from the archive, then run the following command, in order to make the dataset coherent with the previous ones:
```bash
mapshaper -i file.geojson -each 'admin_level=admin_level.toString();id=id.toString()' -o out.geojson
```

Finally, rename the file `out.geojson` into the nation name in lowercase (e.g. `san marino.geojson` for San Marino) and move it to the subdirectory `states`. You can change the file names by editing the file [state.rb](https://github.com/Vonvikken/svg-maps/blob/master/lib/svg_maps_italy/state.rb).

# Coastal lagoons
Four Italian regions (Veneto, Friuli-Venezia Giulia, Emilia-Romagna and Toscana) feature quite important coastal lagoons, whose the most famous is perhaps the one in which the city of Venice lies. In the original datasets these are not shown, resulting as solid land: you can optionally "carve" the actual coastline for better and more accurate visual results, simply executing the script [cut_lagoons.sh](https://github.com/Vonvikken/svg-maps/blob/master/scripts/cut_lagoons.sh) after having downloaded the region datasets.
