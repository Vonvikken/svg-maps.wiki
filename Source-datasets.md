The source datasets consist in a file for each of the 20 Italian regions and one for each of the countries that share a border with Italy (France, Switzerland, Austria, Slovenia, San Marino and Vatican City). You have to download them on your local drive and perform some operations (maybe one day I will implement a way to automate it...). The default dataset location is in the subdirectory `data` of the working directory, but can be changed via command line option.

# Administrative entities
## Italian regions
Create the subdirectory `regions` in the dataset directory, then go to http://overpass-turbo.eu/ and enter the following query:

```
[out:json][timeout:25];
area["ISO3166-2"="IT-xx"]->.searchArea;
(
  node["boundary"="administrative"]["admin_level"="4"](area.searchArea);
  node["boundary"="administrative"]["admin_level"="6"](area.searchArea);
  node["boundary"="administrative"]["admin_level"="8"](area.searchArea);
  relation["boundary"="administrative"]["admin_level"="4"](area.searchArea);
  relation["boundary"="administrative"]["admin_level"="6"](area.searchArea);
  relation["boundary"="administrative"]["admin_level"="8"](area.searchArea);
);
out body;
>;
out skel qt;
```
replacing the string `IT-xx` with the ISO 3166-2:IT code for the corresponding region (you can find it [here](https://it.wikipedia.org/wiki/ISO_3166-2:IT#Regioni)). Execute it and download the result as GeoJson.

Save the file into the `regions` directory with the extension `.geojson`, whereas the name is the one of the region in lowercase (e.g. `friuli-venezia giulia.geojson` for Friuli-Venezia Giulia). The only exception is Valle d'Aosta (due to the apostrophe), whose file name should be `valle aosta.geojson`.
If you prefer you can always change the names by editing the file [region.rb](https://github.com/Vonvikken/svg-maps/blob/master/lib/svg_maps_italy/region.rb).

## Foreign countries
Using the previous method for the foreign countries is difficult because the data would show the maritime boundaries instead of the coastline. A simpler approach is shown below.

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
mapshaper -i file.geojson -each 'admin_level=admin_level.toString();id=id.toString()' -rename-fields @id=id -o out.geojson
```

Finally, rename the file `out.geojson` into the nation name in lowercase (e.g. `san marino.geojson` for San Marino) and move it to the subdirectory `states`. You can change the file names by editing the file [state.rb](https://github.com/Vonvikken/svg-maps/blob/master/lib/svg_maps_italy/state.rb).

# Coastal lagoons
Four Italian regions (Veneto, Friuli-Venezia Giulia, Emilia-Romagna and Toscana) feature quite important coastal lagoons, whose the most famous is perhaps the one in which the city of Venice lies. In the original datasets these are not shown, resulting as solid land: you can optionally "carve" the actual coastline for better and more accurate visual results, using the procedure described below.
1. Create the subdirectory `water` in `data`.
2. Go to http://overpass-turbo.eu/ and run this query:
   ```
   [out:json][timeout:60];
   (
     area[name="Friuli Venezia Giulia"];
     area[name="Veneto"];
     area[name="Toscana"];
     area[name="Emilia-Romagna"];
   )->.searchArea;
   (
     nwr[natural=water][water=lagoon](area.searchArea);
     nwr[natural=water][name="Valli di Comacchio"](area.searchArea);
   );
   out body;
   >;
   out skel qt;
   ```
3. Download the result in GeoJSON format, rename it as `lag.geojson` and move it into the `water` subdirectory.
4. Go to the `scripts` directory and execute `cut_lagoons.sh`. This will perform all the operations needed to define the actual coastlines and will replace the old dataset files for the four said regions.