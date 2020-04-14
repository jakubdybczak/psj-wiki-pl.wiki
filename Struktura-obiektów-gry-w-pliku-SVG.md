Paker skoczni jako jeden z elementów wejścia przyjmuje plik SVG. Nie jest to byle jaki plik SVG - paker przyjmuje rozszerzone pliki SVG o przestrzeń nazw "psjhill". Dzięki takim znacznikom możemy przekazać pakerowi, jakie elementy ma eksportować i w jaki sposób. Można też przekazać informację dotyczące fizyki skoczni - gdzie znajdują się rozbieg i zjazd.

### Przestrzeń nazw
Aby rozpocząć pracę z taką przestrzenią nazw, należy stworzyć przykładowy plik SVG np. w Inkscape, a potem ręcznie edytorem tekstu dodać w znaczniku
`<svg`

linię:
`xmlns:psjhill="http://www.cyfrogen.com/develop/psj/namespaces/psjhill"`

Zalecamy jednak pobrać przykładowy projekt tu:
https://github.com/jakubdybczak/psj-hill-editor-docker/tree/master/examples/base_project
Co prawda nie jest on pusty, ale zawsze można usunąć obiekty z pliku SVG.

### Dodawanie znaczników w edytorze Inkscape
Edytor Inkscape pozwala na dodawanie znaczników XML. Aby włączyć taką opcję, należy wybrać opcję `Edycja > Edytor XML...`. Po prawej stronie wyświetli się edytor znaczników. Po wybraniu węzła można wpisać nazwę nowego atrybutu (np. `psjhill:type`) oraz wartość (np. `layer`)

### Warstwy
W każdym edytorze graficznym występują warstwy. Nie inaczej jest w tym przypadku. Gra musi wiedzieć, które elementy wyświetlać za skoczkiem, a które przed skoczkiem. Aby stworzyć warstwę, należy do węzła XML dodać następujące parametry. Najlepszym sposobem na zrobienie tego jest dodanie warstwy w Inkscape, nazwanie jej odpowiednio (np. `background`), wyszukanie jej w edytorze XML (węzeł z parametrem `inkscape:label="background") oraz dodanie następujących parametrów:
```
psjhill:type="layer"
psjhill:layer-type="<TYPE>"
psjhill:layer-num="<NUM>"
psjhill:layer-name="<NAME>"
psjhill:paralax-offset="<NUM>"
```
* `psjhill:type="layer"` - mówi pakerowi, że jest to warstwa
* `psjhill:layer-type="<TYPE>"` - mówi pakerowi, jakiego typu jest to warstwa. <TYPE> to może być:
  * BACKGROUND - wszystkie elementy za skocznią
  * HILL_BODY - "ciało" skoczni
  * HILL_BACKGROUND - elementy na ciele skoczni (są to elementy, które rysowane są nad liniami skoczni, ale za skoczkiem)
  * HILL_FOREGROUND - elementy na ciele skoczni (są to elementy, które rysowane są nad liniami skoczni oraz nad skoczkiem)
  * FOREGROUND - wszystkie elementy przed skocznią
* `psjhill:layer-num="<NUM>"` - mówi pakerowi, która jest to warstwa w kolejności. <NUM> to liczba od 0 do nieskończoności.
* `psjhill:layer-name="<NAME>"` - nazwa warstwy. Służy do możliwości testowania i sprawdzenia, jak długo dana warstwa się rysuje.
* `psjhill:paralax-offset="<NUM>"` - określa jak szybko warstwa porusza się względem skoczka (efekt paralaksy). Parametr niewymagany, domyślnie ustawiany na 1.0 (warstwa porusza się tak samo szybko jak skoczek).

Przykładowa konfiguracja:
```
psjhill:type="layer"
psjhill:layer-type="BACKGROUND"
psjhill:layer-num="1"
psjhill:layer-name="background1"
psjhill:paralax-offset="1.0"
```

# Obiekty
W warstwach mogą znajdować się obiekty (kszałty i tekstury). Ale to temat na inną opowieść. Jest ona dostępna tutaj: https://github.com/jakubdybczak/psj-wiki-pl/wiki/Obiekty-w-pliku-SVG