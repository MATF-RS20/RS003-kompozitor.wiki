# Struktura projekta, i opis specifičnih datoteka

## Datoteke koje nisu deo izvornog koda

### CMakeLists.txt

Ova datoteka definiše _build system_ našeg projekta, koji je u ovom slučaju _CMake_, kako bi razvojno okruženje _CLion_ moglo da ga kompilira. U njemu se definiše koje su izvorne datoteke, i koje biblioteke su neophodne za kompiliranje projekta.

### qml.qrc

Ova datoteka je deo Qt arhitekture, i koristi se za pakovanje _resursa_ (resursi su, u ovom kontekstu, sve datoteke potrebne za rad programa, a koje nisu izvorni kod). Izgleda ovako:

```xml
<RCC>
    <qresource prefix="/">
        <file alias="main.qml">src/qml/main.qml</file>
        <file alias="Track.qml">src/qml/Track.qml</file>
        <file alias="TrackNote.qml">src/qml/TrackNote.qml</file>
    </qresource>
</RCC>
```

Ovime se definiše da je npr. datoteka `src/qml/main.qml` _resurs_ programa, i da je dostupna pod skraćenicom "main.qml" (skraćenica je opciona). Kada ona postane resurs, moguće je pristupiti joj iz programa:

_main.cpp:_
```cpp
...

engine.load(QUrl(QStringLiteral("qrc:/main.qml")));

...
```

### Zašto se koriste QRC i resursi, umesto da se otvaraju datoteke na klasičan C++ način?

Zato što se ovime datoteke "ugrađuju" u izvršivu datoteku, i više nisu zasebna datoteka u sistemu datoteka. To znači da program može da ima datoteke koje su mu potrebne za rad, a da pritom one ne moraju da budu zasebni entiteti u sistemu datoteka, već je izvršiva datoteka samostalno dovoljna za pokretanje, i distribuira se kao jedna izvršiva datoteka, a ne skup izvršive datoteke i ostalih datoteka koje su potrebne za izvršavanje.

## Datoteke koje su deo izvornog koda

U skladu sa [MVVM arhitekturom](https://github.com/MATF-RS20/RS003-kompozitor/wiki/MVVM-arhitektura) koju primenujemo na našem projektu, imamo tri celine koda:

* `playback` direktorijum: on predstavlja **Model** deo arhitekture, odnosno, sadrži C++ kod i programsku logiku.

* `ui_model` direktorijum: on predstavlja **ViewModel** deo arhitekture, odnsno, sadrži kod potreban za formiranje ViewModel-a. Sastoji se od C++-a, ali je sada svestan postojanja QML izvornog koda, pa su klase prilagođene komunikaciji sa QML-om.

* `qml` direktorijum: on predstavlja **View** deo arhitekture, i sadrži QML datoteke koje opisuju grafički korisnički interfejs.