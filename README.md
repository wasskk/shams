# شمس · Shams

![White building volumes on a site model, with the path of the sun above them](cover.jpg)

**[افتح الأداة · Ouvrir l'outil · Open the tool](https://wasskk.github.io/shams/)**

أداة مجانية لدراسة الشمس والظل في كل ولايات الجزائر. تحط المباني تاعك، تختار النهار والساعة، وتشوف الظل وين يطيح.

Outil gratuit d'étude d'ensoleillement pour les 69 wilayas d'Algérie : ombres en 3D, heures de soleil par façade, calcul de casquette et planche A3.

A free sun and shadow study tool for architects and students, for all 69 wilayas of Algeria.

## What it does

- **Shadows in 3D:** place up to 12 building volumes, drag them, change their size and rotation, and watch the shadows move
- **Sun path:** the arc of the day with its hours, plus the solstices and the equinox
- **Hours of sun:** for each facade and the roof, with the shadows of the other buildings counted
- **Overhang sizing:** a live section of the window, the depth needed to shade it in summer, and a chart of the whole year
- **A3 sheet:** nine shadow plans (3 dates × 3 hours) at a true scale
- **Export:** SVG, PNG, and DXF in metres with one layer per hour
- **Share:** a link that holds the whole project
- **Three languages:** Arabic (Darija), French and English

## How it is calculated

- The sun's position uses the NOAA solar equations. It was compared with a second, independent formula on 957 moments of the year in three places: the largest difference was 0.01°.
- Sunrise and sunset in Algiers were compared with published times on three dates: they agree within one minute.
- Hours of sun are the average of 20 points on each facade, every 10 minutes. Read them as good to about a quarter of an hour.
- The overhang is horizontal and wider than the window. Neighbouring buildings are not counted in that calculation.
- The ground is flat: no hills and no trees. North is true north, not compass north.
- Times are Algerian time (UTC+1). The position of a wilaya is that of its main town, rounded to 0.01°.

This is a study tool. It does not replace a regulatory calculation.

## How it is made

One HTML file, plain JavaScript and WebGL 2. No library and no build step. The model is ray traced: each pixel follows the light to the sun, so the edges of the shadows are exact. Without WebGL 2, the plan view is still drawn.

To run it on your computer, open `index.html` in a browser.

## Where to change things

| Search for | What it changes |
|---|---|
| `const TX=` | all the words, in the three languages |
| `const CITY=` | the wilayas and their coordinates |
| `DEF=` | the project shown the first time |
| `const SKY=` | the colours of the sky and the light, by height of the sun |
| `function sheet` | the A3 sheet |
| `function dxf` | the DXF layers |
