This script runs from command line, with the executable `create_maps`. The generated maps are saved to the subdirectory `out` of the data directory.

# Most frequent use cases

The simplest usage is with the only mandatory option [-p](#-p---province) followed by the province code:
```bash
create_map -p PA
```
It creates a map of the given province (in this case Palermo) without highlighting any _comune_.

If the province shares borders with other states and/or Italian regions, add these with the options [-r](#-r---regions) and [-f](#-f---foreign). 
For example, the province of Bolzano borders with the regions of Lombardia and Veneto, plus with the countries of Austria and Switzerland, so the command will look like this:
```bash
create_map -p BZ -r LOM,VEN -f AT,CH
```
To show the list of the codes of provinces, regions and countries, use respectively the options [-P](#-p---list-provinces), [-R](#-r---list-regions) or [-F](#-f---list-foreign).

For specifying a _comune_ in particular, use the [-c](#-c---comune) option, followed by the name of the _comune_ (in case of multi-language names, use the Italian one):
```bash
create_map -p CA -c "Quartu Sant'Elena"
```
This will create a map with the territory of the given _comune_ highlighted. Use the quotes around the name only if it contains spaces or apostrophes.

Finally, the option [-C](#-c---extract-comuni) will generate the map of each _comune_ of the province into a subdirectory of the `out` directory.

# Options
Here is a detailed list of all the command line options. For most of them there is a short (e.g. `-p`) and a long (e.g. `--province`) form, for the others only the long one. You can also show a detailed summary of these options through the command `create_map -h`.

**[Input](#input)**
- [-p, --province](#-p---province)
- [-r, --regions](#-r---regions)
- [-f, --foreign](#-f---foreign)

**[Output](#output)**
- [-c, --comune](#-c---comune)
- [-C, --extract-comuni](#-c---extract-comuni)

**[Entity codes](#entity-codes)**
- [-P, --list-provinces](#-p---list-provinces)
- [-R, --list-regions](#-r---list-regions)
- [-F, --list-foreign](#-f---list-foreign)

**[Display](#display)**
- [--css-path](#--css-path)
- [-S, --simplify](#-s---simplify)
- [--svg-width](#--svg-width)
- [-b, --bb-padding](#-b---bb-padding)
- [-n, --north-padding](#-n---north-padding)
- [-s, --south-padding](#-s---south-padding)
- [-w, --west-padding](#-w---west-padding)
- [-e, --east-padding](#-e---east-padding)

**[Other](#other)**
- [-d, --data-dir](#-d---data-dir)
- [--add-osm-metadata](#--add-osm-metadata)
- [--no-clean-tmp](#--no-clean-tmp)
- [-h, --help](#-h---help)

---

## Input
These options specify the geographical entities that will be shown in the map.

### -p, --province
Specify in the argument the code of the province to display. **This is the only mandatory option**.

For example:
```bash
create_map -p PA
```
generates a map of the province of Palermo and its surroundings, which include the bordering provinces of the same region. 

Use [-P](#-p---list-provinces) to display the codes of all the Italian provinces or metropolitan cities.

### -r, --regions
If a province borders other regions use this option to specify them, so they will be shown in the surroundings. Use a comma-separated lists of codes in the argument.

The following command:
```bash
create_map -p AP -r ABR,UMB,LAZ
```
creates a map of the province of Ascoli Piceno whose surroundings include the bordering regions of Abruzzo, Umbria and Lazio.

Use [-R](#-r---list-regions) to list the codes of the 20 Italian regions.

### -f, --foreign
If a province borders foreign countries, these can be shown in its surroundings by using this option. Use a comma-separated lists of codes in the argument.

For example:
```bash
create_map -p AO -r PIE -f FR,CH
```
results in a map of the province of Aosta (actually the region of Valle d'Aosta, since it has no provinces) with the surrounding entities, that is the region of Piemonte and the contries of France and Switzerland. 

Use [-F](#-f---list-foreign) to display the codes of the six countries that share a border with Italy.

---

## Output
The default output is a map of the province with the boundaries of its _comuni_ inside, without any further detail. The following options allow to highlight a specific _comune_.

### -c, --comune
If you pass a name of a _comune_ as argument of this option, the script will create a regular map of the province with the territory of the given _comune_ highlighted in another color.
The argument must be surrounded by quotes (`"`) if it includes spaces and/or apostrophes. If the _comune_ has official names in different languages, use the Italian one.
This option is ignored if [-C](#-c---extract-comuni) is used.

For example:
```bash
create_map -p NU -c "Villa Sant'Antonio"
```
generates a map of the province of Nuoro that highlights the territory of the _comune_ of Villa Sant'Antonio.

### -C, --extract-comuni
Use this option, with no arguments, to create a map of each _comune_ of the province (as if it is created by the option [-c](#-c---comune)). The generated maps are saved in a subdirectory of the output directory, named like the province.
Using this options ignores overrides [-c](#-c---comune). 

For example:
```bash
create_map -p LE -C
```
creates a map for each _comune_ of the province of Lecce and saves it into a subdirectory named `Lecce` of the output directory.

---

## Entity codes
These options are used for displaying province, region and country codes. 

### -P, --list-provinces
Display a list of the codes used by the option [-p](#-p---province). The 14 metropolitan cities are shown first, then the provinces, all in alphabetical order.
They correspond to the [ISO 3166-2:IT](https://it.wikipedia.org/wiki/ISO_3166-2:IT) code without the prefix `IT-`.

### -R, --list-regions
Display a list of the codes used by the option [-r](#-r---regions).

### -F, --list-foreign
Display a list of the codes used by the option [-f](#-f---foreign).

---

## Display
Use these options to change the look of the generated maps.

### --css-path
Specify a custom CSS stylesheet for the generated maps. The default CSS is located in `style/style.css`.
Please refer to the [Styling](https://github.com/Vonvikken/svg-maps/wiki/Styling) section of the wiki if you want to write a custom stylesheet.

### -S, --simplify
Simplify the map polygons to reduce the final file size. Its parameter is a number ranging from `1.0` (no simplification) to `0.0` (max simplification), or in other words the ratio of points kept from the original polygon. Default is `1.0`.

For example:
```bash
create_map -p KR -S 0.5
```
generates a map of the province of Crotone retaining only 50% of its original points, thus resulting in a file size roughly half of the unsimplified one.

### --svg-width
Set the default width of the SVG map in pixels. The default value is `1600`.

### -b, --bb-padding
Set the amount of surrounding territory to display around the province map in the four directions, expressed in degrees. The default is `0.05`.

### -n, --north-padding
Set the amount of surrounding territory to display around the province map only for the North direction, expressed in degrees. The default is `0.05`.

### -s, --south-padding
Set the amount of surrounding territory to display around the province map only for the South direction, expressed in degrees. The default is `0.05`.

### -w, --west-padding
Set the amount of surrounding territory to display around the province map only for the West direction, expressed in degrees. The default is `0.05`.

### -e, --east-padding
Set the amount of surrounding territory to display around the province map only for the East direction, expressed in degrees. The default is `0.05`.

---

## Other

### -d, --data-dir
Use this option to set a different directory for the data. This directory contains the source datasets and the `tmp` and `out` subdirectories. The default data directory is `data`.

### --add-osm-metadata
Use this options without arguments if you want to include the OpenStreetMap metadata for each displayed entity. This could result in large file size.

### --no-clean-tmp
This option, without arguments, prevents the `tmp` directory to be cleaned by intermediate files after finish. Used for debugging purposes.

### -h, --help
Show a brief summary of the command line options and exit.
