## Šta je MVVM?

_MVVM_ (_Model-View-ViewModel_) je arhitekturalni obrazac za projektovanje primarno korišćen u softveru koji ima grafički korisnički interfejs, i njegova svrha je razgraničavanje _programske logike_ (eng. _business logic_) od samog grafičkog korisničkog interfejsa, kako bi se umanjila spregnutost između ove dve nezavisne celine.

Sastoji se od tri celine:

* Model - to su programska logika i "stvarni podaci", odnosno sve ono što naš softver u _"back-end"-u_ pruža od funckionalnosti i podataka. U slučaju našeg projekta, _model_ bi sadržao funkcionalnost poput "počni da snimaš", "napravi ton ove frekvencije" i podatke poput "svi snimljeni tonovi" "da li se trenutno snima" i sl.

* View - to je grafički korisnički interfejs, u našem projektu napisan u okviru [_QML_ datoteka](https://github.com/MATF-RS20/RS003-kompozitor/wiki/QML-i-Qt-Quick).

* ViewModel - to je posrednik između Model-a i View-a. Može se smatrati da je ViewModel implementacija _Posrednik_ obrasca za projektovanje, čiji je primarni cilj da umanji spregnutost. Ova komponenta čini da se Model i View razvijaju nezavisno, i da "ne znaju" za postojanje onog drugog. U našem projektu, ovo je posebno korisno, jer su izvorni kodovi za Model i izvorni kodovi za View napisani u različitim programskim jezicima.

## Tok dešavanja u našem projektu

Iako to nije striktno deo MVVM obrasca, mi ćemo implementirati **jednosmerni tok podataka** na ovaj način:

**Podaci se kreću "na-dole"**

**Događaji se kreću "na-gore"**

![Jednosmerni tokovi](https://github.com/MATF-RS20/RS003-kompozitor/blob/master/wiki/mvvm.png)

Ovim postižemo to da se podaci menjaju na tačno jednom mestu, čime se pojednostavljuje arhitektura, jer se primenjuje princip jedinstvene odgovornosti, i usput se ostvaruje princip "jedinstvenog izvora istine" (eng. [_Single source of truth_](https://en.wikipedia.org/wiki/Single_source_of_truth)). Princip jednosmernog toka podataka koriste biblioteke poput [Android Jetpack Compose](https://developer.android.com/jetpack/compose) i [React](https://reactjs.org/).

Primer ovoga bi bio sledeći:

U grafičkom korisničkom interfejsu, imamo Dugme. Iz korisničke perspektive, funckionalnost koju ovo Dugme ima je da doda neku novu stavku u Listu, koja je takođe deo grafičkog korisničkog interfejsa. Lista je svoje podatke inicijalno dobila od ViewModel-a. Dugme **neće** biti implentirano tako da ono svojeručno dodaje novu stavku u Listu, već će biti implementirano tako da poziva akciju ViewModel-a `dodajUListu`, gde će onda ViewModel dodati novu stavku u listu (ovaj put, ne Listu kao grafički interfejs, nego listu kao skup podataka u memoriji), obraćajaći se Model-u za implementaciju, a zatim će ViewModel da ažurira grafički prikaz Liste. Događaj `dodajUListu` je putovao putanjom View->ViewModel->Model, odnosno, **na-gore**, a novi podatak u listi je putovao putanjom Model->ViewModel->View, odnosno, **na-dole**.