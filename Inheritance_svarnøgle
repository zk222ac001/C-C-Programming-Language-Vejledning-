# Facit til Inheritance i C++

Hver kodeblok er et selvstændigt program. Kompilér én fil ad gangen. Til mini-projektet kan du fx bruge `g++ -std=c++17 dyreinternat.cpp -o dyreinternat` og køre `./dyreinternat` på Linux eller macOS.

## Afsnit 7 · Kat arver fra Dyr

`Kat minKat;` opretter ét objekt. Kaldet `minKat.spis()` bruger den offentlige funktion fra `Dyr`, mens `minKat.miav()` bruger kattens egen funktion. Offentlig nedarvning gør `spis()` tilgængelig på katten, så én definition i `Dyr` er tilstrækkelig.

**afsnit7.cpp**

```cpp
#include <iostream>

using namespace std;

class Dyr {
public:
    void spis() const {
        cout << "Dyret spiser.\n";
    }
};

class Kat : public Dyr {
public:
    void miav() const { cout << "Katten siger miav!\n"; }
};

int main() {
    Kat minKat;
    minKat.spis();
    minKat.miav();
    return 0;
}
```

**Faktisk output**

```text
Dyret spiser.
Katten siger miav!
```

## Opgave 1 · Flere dyr

`Fugl` arver offentligt fra `Dyr`. Derfor kan `main()` kalde `minFugl.spis()`. Den samme definition bruges af hunden og katten. Hver af de tre klasser definerer sin egen lyd.

**opgave1.cpp**

```cpp
#include <iostream>

using namespace std;

class Dyr {
public:
    void spis() const {
        cout << "Dyret spiser.\n";
    }
};

class Hund : public Dyr {
public:
    void goe() const { cout << "Hunden siger vov!\n"; }
};

class Kat : public Dyr {
public:
    void miav() const { cout << "Katten siger miav!\n"; }
};

class Fugl : public Dyr {
public:
    void syng() const { cout << "Fuglen synger!\n"; }
};

int main() {
    Hund minHund;
    Kat minKat;
    Fugl minFugl;

    minHund.spis();
    minHund.goe();
    minKat.spis();
    minKat.miav();
    minFugl.spis();
    minFugl.syng();
    return 0;
}
```

**Faktisk output**

```text
Dyret spiser.
Hunden siger vov!
Dyret spiser.
Katten siger miav!
Dyret spiser.
Fuglen synger!
```

## Opgave 2 · Navne og constructors

Når vi skriver `Hund hund("Buster");`, modtager hundens constructor navnet. `: Dyr(navn)` sender det videre til basisklassens constructor, som gemmer det i hundens egen `Dyr`-del. Feltet er privat i `Dyr`. `Hund` kan læse en kopi gennem den offentlige funktion `hentNavn()`. Det afsluttende `const` betyder, at kaldet ikke ændrer objektets tilstand.

**opgave2.cpp**

```cpp
#include <iostream>
#include <string>

using namespace std;

class Dyr {
private:
    string navn;

public:
    explicit Dyr(string navn) : navn(navn) {}

    string hentNavn() const { return navn; }

    void spis() const {
        cout << navn << " spiser.\n";
    }
};

class Hund : public Dyr {
public:
    explicit Hund(string navn) : Dyr(navn) {}

    void goe() const { cout << "Hunden siger vov!\n"; }
};

class Kat : public Dyr {
public:
    explicit Kat(string navn) : Dyr(navn) {}

    void miav() const { cout << "Katten siger miav!\n"; }
};

class Fugl : public Dyr {
public:
    explicit Fugl(string navn) : Dyr(navn) {}

    void syng() const { cout << "Fuglen synger!\n"; }
};

int main() {
    Hund hund("Buster");
    Kat kat("Luna");
    hund.spis();
    kat.spis();
    return 0;
}
```

**Faktisk output**

```text
Buster spiser.
Luna spiser.
```

## Opgave 3 · Alder med kontrol

Et privat aldersfelt samler kontrollen ét sted. `saetAlder(-2)` returnerer `false`, før tildelingen bliver udført. Derfor har Buster stadig alderen 3 efter forsøget. Nul er en gyldig alder. Med et offentligt felt kunne en kalder omgå kontrollen ved direkte tildeling.

**opgave3.cpp**

```cpp
#include <initializer_list>
#include <iostream>
#include <string>

using namespace std;

class Dyr {
private:
    string navn;
    int alder = 0;

public:
    explicit Dyr(string navn) : navn(navn) {}

    string hentNavn() const { return navn; }

    bool saetAlder(int nyAlder) {
        if (nyAlder < 0) {
            return false;
        }
        alder = nyAlder;
        return true;
    }

    int hentAlder() const { return alder; }

    void spis() const {
        cout << navn << " spiser.\n";
    }
};

class Hund : public Dyr {
public:
    explicit Hund(string navn) : Dyr(navn) {}

    void goe() const { cout << "Hunden siger vov!\n"; }
};

class Kat : public Dyr {
public:
    explicit Kat(string navn) : Dyr(navn) {}

    void miav() const { cout << "Katten siger miav!\n"; }
};

class Fugl : public Dyr {
public:
    explicit Fugl(string navn) : Dyr(navn) {}

    void syng() const { cout << "Fuglen synger!\n"; }
};

int main() {
    Hund hund("Buster");
    cout << boolalpha << "Startalder: " << hund.hentAlder() << '\n';
    for (int input : {3, -2, 0}) {
        bool godkendt = hund.saetAlder(input);
        cout << input << " -> " << godkendt << ", alder: " << hund.hentAlder() << '\n';
    }
    return 0;
}
```

**Faktisk output**

```text
Startalder: 0
3 -> true, alder: 3
-2 -> false, alder: 3
0 -> true, alder: 0
```

## Opgave 4 · Oprettelse og afslutning

Et `Hund`-objekt indeholder en `Dyr`-del. C++ initialiserer denne del først, så hundens constructor kan bruge det færdiginitialiserede navn. Når blokken slutter, kører `~Hund()` først. Dermed er de nedarvede data stadig tilgængelige under hundens oprydning. Derefter kører `~Dyr()`, og programmet fortsætter efter blokken.

**opgave4.cpp**

```cpp
#include <iostream>
#include <string>

using namespace std;

class Dyr {
private:
    string navn;
    int alder = 0;

public:
    explicit Dyr(string navn) : navn(navn) {
        cout << "Dyr oprettes.\n";
    }

    string hentNavn() const { return navn; }

    ~Dyr() { cout << "Dyr afsluttes.\n"; }

    bool saetAlder(int nyAlder) {
        if (nyAlder < 0) {
            return false;
        }
        alder = nyAlder;
        return true;
    }

    int hentAlder() const { return alder; }

    void spis() const {
        cout << navn << " spiser.\n";
    }
};

class Hund : public Dyr {
public:
    explicit Hund(string navn) : Dyr(navn) {
        cout << "Hund oprettes.\n";
    }

    ~Hund() { cout << "Hund afsluttes.\n"; }

    void goe() const { cout << "Hunden siger vov!\n"; }
};

class Kat : public Dyr {
public:
    explicit Kat(string navn) : Dyr(navn) {}

    void miav() const { cout << "Katten siger miav!\n"; }
};

class Fugl : public Dyr {
public:
    explicit Fugl(string navn) : Dyr(navn) {}

    void syng() const { cout << "Fuglen synger!\n"; }
};

int main() {
    {
        Hund hund("Buster");
    }
    cout << "Blokken er afsluttet.\n";
    return 0;
}
```

**Faktisk output**

```text
Dyr oprettes.
Hund oprettes.
Hund afsluttes.
Dyr afsluttes.
Blokken er afsluttet.
```

## Opgave 5 · Halsbånd og komposition

En hund **er et** dyr og **har et** halsbånd. `Hund : public Halsbaand` ville lade kode bruge en hund som et halsbånd. Det beskriver relationen forkert. Med `Halsbaand halsbaand;` ejer hver hund sit eget halsbånd. `halsbaand(farve)` opretter det med den angivne farve.

**opgave5.cpp**

```cpp
#include <iostream>
#include <string>

using namespace std;

class Halsbaand {
private:
    string farve;

public:
    explicit Halsbaand(string farve) : farve(farve) {}

    string hentFarve() const { return farve; }
};

class Dyr {
private:
    string navn;

public:
    explicit Dyr(string navn) : navn(navn) {}

    string hentNavn() const { return navn; }

    void spis() const {
        cout << navn << " spiser.\n";
    }
};

class Hund : public Dyr {
private:
    Halsbaand halsbaand;

public:
    Hund(string navn, string farve) : Dyr(navn), halsbaand(farve) {}

    void visInfo() const {
        cout << hentNavn() << " har et " << halsbaand.hentFarve() << " halsbaand.\n";
    }

    void goe() const { cout << "Hunden siger vov!\n"; }
};

int main() {
    Hund hund("Buster", "roedt");
    hund.visInfo();
    hund.spis();
    return 0;
}
```

**Faktisk output**

```text
Buster har et roedt halsbaand.
Buster spiser.
```

## Afsnit 9 · Mini-projektet Dyreinternat

Fire lokale objekter får hver sit navn og sin egen alder. Begge hunde har også et halsbånd. Hjælpefunktionen `visDyr(const Dyr& dyr)` læser et eksisterende dyr gennem en reference. Den kan derfor vise fælles oplysninger om alle fire dyr uden at kopiere dem.

**dyreinternat.cpp**

```cpp
#include <iostream>
#include <string>

using namespace std;

class Halsbaand {
private:
    string farve;

public:
    explicit Halsbaand(string farve) : farve(farve) {}

    string hentFarve() const { return farve; }
};

class Dyr {
private:
    string navn;
    int alder = 0;

public:
    explicit Dyr(string navn) : navn(navn) {}

    string hentNavn() const { return navn; }

    bool saetAlder(int nyAlder) {
        if (nyAlder < 0) {
            return false;
        }
        alder = nyAlder;
        return true;
    }

    int hentAlder() const { return alder; }

    void spis() const {
        cout << navn << " spiser.\n";
    }
};

class Hund : public Dyr {
private:
    Halsbaand halsbaand;

public:
    Hund(string navn, string farve) : Dyr(navn), halsbaand(farve) {}

    void visInfo() const {
        cout << hentNavn() << " har et " << halsbaand.hentFarve() << " halsbaand.\n";
    }

    void goe() const { cout << "Hunden siger vov!\n"; }
};

class Kat : public Dyr {
public:
    explicit Kat(string navn) : Dyr(navn) {}

    void miav() const { cout << "Katten siger miav!\n"; }
};

class Fugl : public Dyr {
public:
    explicit Fugl(string navn) : Dyr(navn) {}

    void syng() const { cout << "Fuglen synger!\n"; }
};

void visDyr(const Dyr& dyr) {
    cout << dyr.hentNavn() << ", " << dyr.hentAlder() << " aar.\n";
    dyr.spis();
}

int main() {
    Hund buster("Buster", "roedt");
    Hund bella("Bella", "blaat");
    Kat luna("Luna");
    Fugl pip("Pip");

    buster.saetAlder(3);
    bella.saetAlder(5);
    luna.saetAlder(2);
    pip.saetAlder(1);

    visDyr(buster);
    buster.visInfo();
    buster.goe();
    visDyr(bella);
    bella.visInfo();
    bella.goe();
    visDyr(luna);
    luna.miav();
    visDyr(pip);
    pip.syng();

    bool godkendt = buster.saetAlder(-2);
    cout << "Alder -2 for Buster: " << (godkendt ? "godkendt" : "afvist")
         << ". Alder bagefter: " << buster.hentAlder() << " aar.\n";
    return 0;
}
```

**Faktisk output**

```text
Buster, 3 aar.
Buster spiser.
Buster har et roedt halsbaand.
Hunden siger vov!
Bella, 5 aar.
Bella spiser.
Bella har et blaat halsbaand.
Hunden siger vov!
Luna, 2 aar.
Luna spiser.
Katten siger miav!
Pip, 1 aar.
Pip spiser.
Fuglen synger!
Alder -2 for Buster: afvist. Alder bagefter: 3 aar.
```

### Klassediagram

```mermaid
classDiagram
    Dyr <|-- Hund
    Dyr <|-- Kat
    Dyr <|-- Fugl
    Hund "1" *-- "1" Halsbaand
```

Den hule trekant peger på basisklassen. Den fyldte rombe ved `Hund` viser, at halsbåndet er en del af hundeobjektet.

### Testtabel

| Input eller handling | Forventet resultat | Faktisk resultat | Status |
|---|---|---|---|
| Ny hund i opgave 3 | Alder 0 | 0 | Bestået |
| Sæt alder til 3 | true, alder 3 | true, alder 3 | Bestået |
| Sæt derefter alder til −2 | false, alder fortsat 3 | false, alder 3 | Bestået |
| Sæt derefter alder til 0 | true, alder 0 | true, alder 0 | Bestået |
| Vis Buster, Bella, Luna og Pip i mini-projektet | Aldre 3, 5, 2 og 1 | 3, 5, 2 og 1 i rækkefølge | Bestået |
| Vis hundenes halsbånd | Buster har rødt, Bella har blåt | Buster viser `roedt`, Bella viser `blaat` | Bestået |
| Kald spis og dyrets egen funktion på alle fire | Hvert navn vises ved spisning. To hunde gør, katten miaver, fuglen synger | Fire spiselinjer, to gange vov, ét miav og én fuglesang | Bestået |
| Giv Buster alderen −2 i mini-projektet | Ændringen afvises, alder 3 | Afvist, alder 3 | Bestået |

### Refleksion til afleveringen

1. Jeg samlede navn, alder og den fælles spisefunktion i `Dyr`.
2. Hver hund, kat og fugl har sine egne værdier, selvom de bruger den samme kode.
3. Jeg definerede dyrenes lyde i de afledte klasser, fordi lyden afhænger af dyret.
4. Jeg gjorde navn og alder private og brugte offentlige læsefunktioner til at vise dem.
5. Jeg lod `saetAlder()` kontrollere værdien før tildeling, så et ugyldigt forsøg bevarer den gamle alder.
6. Jeg brugte komposition til halsbåndet, så hver hund kan have sin egen farve.

