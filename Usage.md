This script runs from command line, with the executable `create_maps`. The generated maps are saved to the subdirectory `out` of the data directory.

The simplest usage is the following, using the only mandatory option `-p`, followed by the province code:
```bash
create_map -p PA
```
It creates a map of the given province (in this case Palermo) without highlighting any _comune_.

If the province shares borders with other states and/or Italian regions, add these with the options `-r` and `-f`. For example, the province of Bolzano borders with the regions of Lombardia and Veneto, plus with the countries of Austria and Switzerland, so the command will look like this:
```bash
create_map -p BZ -r LOM,VEN -f AT,CH
```
To show the list of the codes of provinces, regions and countries, use respectively the options `-P`, `-R` or `-F`.

For specifying a _comune_ in particular, use the `-c` option, followed by the name of the _comune_ (in case of multi-language names, use the Italian one):
```bash
create_map -p CA -c "Quartu Sant'Elena"
```
This will create a map with the territory of the given _comune_ highlighted. Use the quotes around the name only if it contains spaces or apostrophes.

Finally, the option `-C` will generate the map of each _comune_ of the province into a subdirectory of the `out` directory.

_To do: other options._