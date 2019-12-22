Ponekada želimo da pravimo kompleksnije QML komponente od onih osnovnih koje su nam date (i da ih ponovo koristimo na više mesta), ili jednostavno želimo da izdvojimo neki deo koda u zasebnu datoteku, kako bi pojednostavili organizaciju. Iz ovih razloga, pravimo nove QML komponente. Ilustrovaćemo na primeru korišćenja [Track.qml](https://github.com/MATF-RS20/RS003-kompozitor/blob/master/src/qml/Track.qml) datoteke.

1. Napravimo novu QML datoteku: `Track.qml`

2. Naznačimo da je ova datoteka resurs projekta, pomoću QRC datoteke:

```xml
<RCC>
    <qresource prefix="/">
        <file alias="main.qml">src/qml/main.qml</file>
        <!-- Narednom linijom je dodajemo u projekat -->
        <file alias="Track.qml">src/qml/Track.qml</file> 
        <file alias="TrackNote.qml">src/qml/TrackNote.qml</file>
    </qresource>
</RCC>
```

3. Definišemo sadžaj `Track.qml` datoteke:

```qml
import QtQuick 2.12

import kompozitor 1.0

Rectangle {
    id: track
    property var notes : []
    
    ...
}
```
Time što smo naveli `notes` kao **`property`** `var`, omogućavamo da to postane svojstvo ove komponente, koje može da se po potrebi menja od spolja, na mestima gde se ova komponenta koristi. Ova komponenta nasleđuje sva svojstva njenog korenog elementa, koji je u ovom slučaju `Rectangle` - Track će imati svojstva poput `width`, `height`, `color` i slično, iako to nismo eksplicitno naveli.

4. Korišćenje komponente u drugim klasama

Komponenta je sada spremna za korišćenje u drugim QML datotekama, na najprirodniji način:

```qml
Column {

    ...

    Track {
        // Možemo da postavimo ove parametre, jer je Track ujedno i Rectangle
        width: 150
        height: 200

        // Možemo da postavimo ovaj parametar, jer smo ga naznačili kao property kada smo
        // definisali Track
        notes: mainModel.notes
    }
}
```