Four Italian regions (Veneto, Friuli-Venezia Giulia, Emilia-Romagna and Toscana) feature quite important coastal lagoons, among which the most famous is perhaps the one in which lies the city of Venice. In the original datasets these are not shown, resulting as solid land, but you can optionally "carve" the actual coastline for better and more accurate visual results.

To perform these changes, simply execute the script [`cut_lagoons.sh`](https://github.com/Vonvikken/svg-maps/blob/master/scripts/cut_lagoons.sh) (after having downloaded the datasets of the Italian regions, as explained [here](https://github.com/Vonvikken/svg-maps/wiki/Source-datasets#italian-regions)). It will download the coastlines and will change the dataset files for the aforementioned regions (you might want to backup them before).

You can see below a comparison of the province of Venice without (_left_) and with (_right_) the actual lagoon coastline:
Without lagoon             |  With lagoon
:-------------------------:|:-------------------------:
<img src="https://github.com/Vonvikken/svg-maps/blob/master/img/Venezia_no_lagoon.svg" width="500" alt="Venice without lagoon"/>|<img src="https://github.com/Vonvikken/svg-maps/blob/master/img/Venezia.svg" width="500" alt="Venice with lagoon"/>
