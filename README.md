# Terrella content

The files the globe app [Terrella](https://play.google.com/store/apps/details?id=com.globus.globus)
downloads by itself after the install. The app takes them from its own server; when that one
cannot be reached, it takes them from here, from the [release](../../releases/tag/v1).

They are made for the app alone. The data for people, roads, railways and cities as GeoJSON, is in
[Terrella-data](https://github.com/DartVadius/Terrella-data).

| file | what |
|---|---|
| `list.json` | the versions the app goes by, with their checksums |
| `lang-<code>` | the app in one language: its texts and the names on the maps |
| `numbers`, `numbers-cities` | the numbers on the cards |
| `arms`, `arms-cities` | the coats of arms and the seals of cities |
| `satellite` | the satellite Earth in close-up |

## Sources and licences

- **Names and facts:** Wikidata (CC0); Wikipedia (CC BY-SA 4.0).
- **Countries' statistics:** World Bank, World Development Indicators (CC BY 4.0); UNESCO World Heritage
  List (CC BY-SA 4.0); Glottolog and the World Happiness Report (CC BY 4.0); V-Dem by Our World in Data
  (CC BY-SA 4.0); OurAirports (public domain).
- **Climate:** CHELSA V2.1 (CC0), NASA GISTEMP v4 and NOAA OI SST (public domain), Deutscher
  Wetterdienst, GPCC (CC BY 4.0).
- **Coats of arms and seals:** Wikimedia Commons, public domain, CC BY and CC BY-SA. The author and the
  licence of each picture that asks for it are in the file itself, in its piece `credits.json`.
- **Satellite Earth:** NASA Blue Marble (public domain).
- **Maps:** Natural Earth (public domain).

The same credits stand in the app, under About.
