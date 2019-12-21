## Šta je QML?

_QML_ je jezik za modelovanje grafičkog korisničkog interfejsa. Ono po čemu je on drugačiji od _XML_-a, je u tome što on nije jezik za označavanje (_markup language_), već može sadržati i naredbe, zasnovane na _Javascript_ jeziku.

```qml
Button {
    text: "Click me"
    width: 200
    height: 100

    onClicked: {
        console.log("Unutar ovakvih blokova je kod skoro identičan Javascript-u")
    }
}
```

Ono što je bitno je da nije moguće pisati naredbe u svakom delu _QML_ koda. Ovako nešto **nije** validno:

```qml
Rectangle {
   property var isRed: true

   if (isRed) {
      color: "red"
   } else {
      color: "blue"
}
```

U ovom smislu, _QML_ se ponaša slično kao neka struktura slična mapi, ili nekom primitivnom objektu - moguće je samo deklarisanje novih svojstava (eng. _property_), i dodela izraza nekim postojećim svojstvima. Da bi se došlo do imperativnog koda, on mora biti deo funkcije, kao što se, u prethodnom primeru, vidi da je JS kod "dodeljen" na `onClicked` svojstvo. Kada smo unutar tog bloka, možemo da pišemo JS kod.

Doduše, ponekada možemo da izbegnemo komplikovanje sa ugnježdenim JS kodom, tako što ne koristimo naredbe, već izraze. Ovo je validna QML sintaksa, koja predstavlja ispravku predhodnog primera:

```qml
Rectangle {
   property var isRed: true

   color: isRed ? "red" : "blue"
}
``` 


## Kada koristiti _C++_, a kada _QML_?

To što je moguće pisati programski kod u okviru _QML_-a, ne znači da tu kod treba da pišemo u svakoj situaciji. Konkretno, naš projekat je organizovan tako da _QML_ služi za opis _GKI_-a, a _C++_ nam služi za bilo kakvu programsku logiku. Doduše, ponekad postoji neka logika **koja je neophodna za grafički interfejs**, i tada ona ne pripada _C++_-u, već se ugnježduje direktno u _QML_. Na primer, potrebno je da, za zadata početna i krajna vremena nota, prikazati note vizuelno, tako da su njihovi počeci i njihova trajanja srazmerni stvarnim podacima. Tada koristimo logiku u okviru _QML_-a. Ovo je odlomak iz `Track.qml` koji to ilustruje:

```qml
for (var i = 0; i < notes.length; i++) {
    var note = notes[i];
    var noteStartX = note.start * pixelsPerSecond
    var noteWidth = (note.end - note.start) * pixelsPerSecond
    var noteHeightOffset = (note.pitch - 1) * noteHeight
    component.createObject(track,
        {"x": noteStartX,
         "y": noteHeightOffset,
         "height": noteHeight,
         "width": noteWidth}
    )
}
```
Kao rezultat koda čiji je ovo odlomak, dobijamo ovo:

![Track](https://github.com/MATF-RS20/RS003-kompozitor/blob/master/wiki/track.png)

Poenta je da nismo mogli, niti je prigodno, da ovo radimo kroz _C++_, jer se ovo tiče tehničkih detalja grafičkog interfejsa, dok _C++_ deo projekta sadrži logiku i podatke koji su vezani za grafički prikaz samo onoliko koliko je to neophodno (i.e. veza je poprilično apstraktna).

## Qt Quick

_Qt Quick_ je efektivno standardna biblioteka za _QML_, koja sadrži sve elemente koji su nam potrebni za izgradnju interfejsa, uključujući klase poput `Button`, `Group`, `ListView`, `Column`, `Row`, etc. 

Da bi oni bili dostupni, potrebno je uključiti ih, pomoću `import` naredbi:

```qml
import QtQuick 2.12
import QtQuick.Window 2.12
import QtQuick.Controls 2.12
import QtQuick.Layouts 1.12
```
## Događaji u Qt Quick

Moguće je definisati ponašanje koje se dešava kada se emituje neki od signala Qt Quick komponenti. Tipičan primer je reagovanje na klik dugmeta. Ovo su neki najčešće-korišćeni događaji:

* `Component.OnCompleted` - Ovaj signal se emituje kada je komponenta učitana u memoriju, i spremna je da se iscrta. Ovo efektivno predstavlja most između deklarativnog koda, i imperativnog (_JS_) koda. Tipičan primer je kada je se pravi zasebna komponenta, koja onda nešto "pametno" radi na osnovu podataka koji su joj prosleđeni. Za primer, pogledati `Track.qml`.

* `onClicked` - Ovaj signal se emituje kada se klikne na dugme
* `onPressed` - Ovaj signal se emituje kada se pritisne dugme - razlika između `onClicked` i `onPressed` je u tome što se `onPressed` emituje odmah kada se dugme pritisne, a `onClicked` se emituje tek kada se dugme pritisne, a zatim i pusti.
* `onReleased` - Ovaj signal se emituje kada se dugme pusti.