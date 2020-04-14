## Obiekty w pliku SVG

## Wstęp
W poprzednim artykule mówiliśmy o tym, jak edytować węzły i dodawać znaczniki. W tym momencie zakładam, że wiesz, jak się je dodaje. Jeśli nie wiesz to odsyłam spowrotem: https://github.com/jakubdybczak/psj-wiki-pl/wiki/Struktura-obiekt%C3%B3w-gry-w-pliku-SVG

## Obiekty specjalne
Obiekty specjalne pozwalają na określenie, które elementy obrazka SVG oznaczają np. linię oznaczającą fizykę skoczni. Te obiekty **nie muszą** znajdować się w żadnej warstwie.

### Rozbieg
Ten obiekt specjalny pozwala na określenie linii fizyki rozbiegu.
```
psjhill:type="special"
psjhill:special-type="in-run-physics"
```

### Miejsce na belki startowe
Ten obiekt specjalny pozwala na określenie linii, gdzie znajdują się belki startowe. Najczęściej znajduje się ona na rozbiegu.
```
psjhill:type="special"
psjhill:special-type="start-gate-area"
```

### Zjazd
Ten obiekt specjalny pozwala na określenie linii fizyki zjazdu.
```
psjhill:type="special"
psjhill:special-type="out-run-physics"
```

### Góra zjazdu
Ten obiekt specjalny pozwala na określenie linii granicy góry zjazdu. Dzięki temu elementowi gra wie, gdzie przyciąć generowaną linię "HS".
```
psjhill:type="special"
psjhill:special-type="out-run-top"
```

### Dół zjazdu
Ten obiekt specjalny pozwala na określenie linii granicy dołu zjazdu. Dzięki temu elementowi gra wie, gdzie przyciąć generowaną linię "HS".
```
psjhill:type="special"
psjhill:special-type="out-run-bottom"
```

### Rozmiar skoczni
Ten obiekt specjalny pozwala na wizualne określenie, gdzie jest rozmiar skoczni. Dzięki temu gra wie, gdzie narysować taką linię. Ta linia musi przecinać linię zjazdu.
```
psjhill:type="special"
psjhill:special-type="hill-size-cross"
```

### Środek paralaksy
Ten obiekt specjalny (dowolny kształt) oznacza środek paralaksy, według którego bądą liczone odchylenia w przypadku warstw z współczynnikiem paralaksy innym od 1.0. 
```
psjhill:type="special"
psjhill:special-type="viewpoint"
```

## Obiekty zwykłe
Obiekty zwykłe pozwalają na dodawanie kształtów, tekstur do mapy. Każdy z nich **musi** znajdować się w jakieś warstwie.

### Kształt
Obiekt kształtu - czyli po prostu ścieżka z wypełnieniem. Występują pewne ograniczenia - musi być to kolor stały (nie gradient).
```
psjhill:type="shape"
psjhill:id="shape1"
```

Można dodać też dodatkowe parametry:
```
psjhill:visibility-if-modes="DAY|NIGHT|ALWAYS" // widoczność tylko przy wybranej pogodzie
psjhill:shape-generate-type="NODES|DISTANCE" // tryb cięcia ścieżki, domyślnie DISTANCE
psjhill:shape-generate-distance-between-nodes="10.0" // co ile ciąć ścieżkę (w przypadku type=DISTANCE)
psjhill:shape-generate-nodes-count-between="10" // jak wiele węzłów generować pomiędzy węzłami (w przypadku type=NODES)
psjhill:shape-cut-enabled="true|false" // czy włączyć opcję przycinania kształtów
psjhill:shape-cut-grid-size="5" // jak gęsta jest siatka dla przycinania kształtów
```

