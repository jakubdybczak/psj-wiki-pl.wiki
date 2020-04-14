Każdy projekt skoczni składa się z co najmniej 4 plików. Pliki te można zobaczyć w przykładowym projekcie tu:
https://github.com/jakubdybczak/psj-hill-editor-docker/tree/master/examples/base_project

Są to pliki
### 1. build.json
Ten plik przechowywuje:
* metadane o skoczni (nazwa, wersja, kraj, punkt konstrukcyjny, HS, ilość belek startowych, domyślna pogoda itp.) 
* informacje o fizyce (ustawienia wiatru, siły nośnej, itp.)
* informacje o trybach pogodowych (dostępność kilku ustawień pogody)

### 2. mode_day.json
Ten plik przechowywuje:
* informacje o shaderach pogodowych (zmiana koloru, natężenia światła planszy)
* informacje o obiektach w tle (np. słońce)
* informacie o tle (kolor nieba)

### 3. hill.svg
Jest to plik graficzny, na podstawie którego generowany jest kształt skoczni.

### 4. icon.png
Jest to ikonka, która pojawia się w menu gry.