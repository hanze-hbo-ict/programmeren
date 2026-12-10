# Begrippenlijst

Eén begrip, één term. Deze lijst legt vast welke term we gebruiken waar het
materiaal nu nog wisselt, zodat een student niet halverwege de cursus hetzelfde
ding onder een andere naam tegenkomt.

De lijst is normatief: wat hier staat, is de afspraak. Ontbreekt een term die je
vaker gebruikt, voeg hem toe.

Dit document is voor auteurs, niet voor studenten. Het staat bewust buiten
`source/` en maakt geen deel uit van het boek.

## De regel

De schrijfwijzer zegt: gebruik de Engelse vakterm waar die gangbaarder is, en
forceer geen Nederlandse vertaling. Voor dit materiaal werkt dat zo uit:

1. **Is er een Nederlandse term die in het materiaal al domineert, gebruik die.**
   Lijst, lus, klasse en element zijn ingeburgerd; die vertalen we niet terug.
2. **Is er geen Nederlandse term in gebruik, gebruik de Engelse.** Voor string,
   dictionary, integer en float is er geen ingeburgerd Nederlands alternatief.
3. **Bedoel je de taalconstructie zelf, zet die in code-opmaak.** De zin gaat
   over een *lijst*; het type heet `list`. Zo blijft het onderscheid zichtbaar
   tussen het begrip en het Python-woord, en lees je `class` nooit per ongeluk
   als het Nederlandse "klasse".

## Vaste termen

| Begrip | Wij schrijven | Ook aangetroffen | Toelichting |
|---|---|---|---|
| Verzameling waarden op volgorde | **lijst** | list (155×) | Het type heet `list` |
| Reeks tekens | **string** | tekst (197×) | Geen ingeburgerd Nederlands; "tekst" is wat erin staat, niet het type |
| Sleutel-waardepaar-container | **dictionary** | - | Consistent in gebruik |
| Geheel getal | **integer** | geheel getal (3×) | Het type heet `int` |
| Kommagetal | **floating-point getal** | float (9×), kommagetal (4×) | Het type heet `float` |
| Herhaling | **lus** | loop (23×), herhaling (10×) | Ook in samenstellingen: *begrensde lus*, niet *begrensde herhaling* |
| Bouwsteen van een lijst | **element** | item (2×) | |
| De situatie waarin iets zich bevindt | **staat** | state, toestand | Maar het model heet **state machine**; zie hieronder |
| Variabele die in een lus een resultaat opbouwt | **verzamelvariabele** | telvariabele (2×) | Zie de toelichting hieronder |
| Sjabloon voor objecten | **klasse** | class (145×) | Het sleutelwoord is `class` |
| Functie in een klasse | **methode** | - | Meervoud **methoden**, niet *methodes* (37×, tegen 13× methoden). Vastgesteld door de vakdeskundige op 23 september 2026 |
| Exemplaar van een klasse | **object** | instantie (19×) | *Instantie* alleen om de verhouding te noemen: "een object is een instantie van een klasse", of "`foo` is een instantie van `Bar`" om te zeggen dat de klasse van `foo` `Bar` is. Vastgesteld door de vakdeskundige op 23 september 2026 |
| Gegeven dat bij een object hoort, zoals `self.name` | **attribuut** | eigenschap, instance variable (16×), veld | Zo heet het in Python zelf: `AttributeError`, `getattr`. Vastgesteld door de vakdeskundige op 23 september 2026 |
| De methode `__init__` | **constructor** | - | 30×, zonder concurrent |
| Toestand alleen via methoden bereikbaar maken | **encapsulatie** | - | Nieuw in PGM2 week 5; niet *inkapseling*. Vastgesteld door de vakdeskundige op 23 september 2026 |
| Object dat andere objecten als onderdeel heeft | **compositie** | - | Nieuw in PGM2 week 5; niet *objectcompositie*, *samenstelling* of *heeft-een-relatie*. *Functiecompositie* nooit afkorten tot *compositie*; zie hieronder. Vastgesteld door de vakdeskundige op 23 september 2026 |
| Een klasse krijgt de attributen en methoden van een andere klasse mee | **overerving** | - | Nieuw in PGM2 week 6. Vastgesteld door de vakdeskundige op 24 september 2026, bij de poort van #270 |
| De klasse die erft | **subklasse** | subclass (practicum-oop) | Nieuw in PGM2 week 6; zie *Overerving* hieronder. Vastgesteld door de vakdeskundige op 24 september 2026 |
| De klasse waarvan geërfd wordt | **superklasse** | basisclass (practicum-oop, 2×) | Nieuw in PGM2 week 6; niet *basisclass* en niet *basisklasse*. Vastgesteld door de vakdeskundige op 24 september 2026 |
| Een subklasse geeft een geërfde methode een eigen versie | **overschrijven** (een methode) | override, overriden (practicum-oop) | Nieuw in PGM2 week 6. Vastgesteld door de vakdeskundige op 24 september 2026 |
| Dezelfde aanroep geeft ander gedrag, afhankelijk van het object | **polymorfisme** | - | Nieuw in PGM2 week 6. Vastgesteld door de vakdeskundige op 24 september 2026 |
| Een object doet mee omdat het de methoden en attributen heeft die worden gebruikt, niet omdat het van een bepaalde klasse is | **duck typing** | - | Nieuw in PGM2 week 6; Engels, want er is geen ingeburgerd Nederlands (regel 2). Vastgesteld door de vakdeskundige op 24 september 2026 |
| Een methode die Python zelf aanroept onder bepaalde omstandigheden, zoals `__eq__` bij `==` | **magische methode** | dunder, speciale methode | Nieuw in PGM2 week 5, gewijzigd op [9 oktober 2026](https://github.com/hanze-hbo-ict/programmeren/issues/375#issuecomment-6076782174), B3: "`__init__` en `__repr__` zijn heel duidelijke voorbeelden van dit concept". De eerdere introductieweek 7 (25 september 2026, #271) vervalt; de term blijft. *Dunder* beschrijft alleen de vorm van de naam, met twee underscores ervoor en erachter, zoals `__init__`; *magische methode* beschrijft dat Python haar zelf aanroept. Vastgesteld door de vakdeskundige op 25 september 2026, bij de poort van #271 |
| Een operator eigen gedrag geven voor objecten van een eigen klasse | **operator overloading** | een operator herdefiniëren (oude `11_basis`) | Nieuw in PGM2 week 7; Engels, want er is geen ingeburgerd Nederlands (regel 2). Vastgesteld door de vakdeskundige op 25 september 2026 |
| Een exception laten optreden, met `raise` | **gooien** (een exception) | raisen (practicum-oop), opwerpen | Nieuw in PGM2 week 7. Vastgesteld door de vakdeskundige op 25 september 2026 |
| Een exception opvangen, met `try`/`except` | **afvangen** (een exception) | opvangen | Nieuw in PGM2 week 7. Vastgesteld door de vakdeskundige op 25 september 2026 |
| Wat het `except`-blok met de fout doet | **afhandelen** | - | Het doel van het afvangen, zoals leeruitkomst P4 het noemt: foutcondities afhandelen. Vastgesteld door de vakdeskundige op 25 september 2026 |
| Wat er in een object staat: de waarden van zijn attributen | **waarde** | - | Tegenover **identiteit**. Niet *gelijkheid*. Vastgesteld door de vakdeskundige op 23 september 2026 |
| Welk object het is, los van wat erin staat | **identiteit** | - | Nagevraagd met `is`. Tegenover **waarde**. Vastgesteld door de vakdeskundige op 23 september 2026 |
| Wat een variabele bevat: ze wijst een object aan | **verwijzing** | - | Niet *aliasing*. Wijzen twee namen hetzelfde object aan, dan is de ene "een tweede naam voor hetzelfde object". Vastgesteld door de vakdeskundige op 23 september 2026 |
| Waarde die je meegeeft | **argument** | - | Bij de definitie heet het een **parameter** |
| Resultaat opleveren | **teruggeven** | - | Niet "returnen" |
| Op het scherm tonen | **afdrukken** | printen (11×), geprint (23×) | Het deelwoord is de grootste vorm en werd niet geteld |
| Een programma starten | **uitvoeren** | draaien (5×) | |
| Een functie gebruiken | **aanroepen** | oproepen (1×) | |
| De aanroep waarmee een functie zichzelf aanroept | **recursieve aanroep** | - | Nieuw in PGM2 week 3. Vastgesteld door de vakdeskundige op 30 september 2026, bij de poort van #332 (VP2) |
| Het geval waarin een recursieve functie zichzelf níet aanroept, maar meteen een antwoord teruggeeft | **basisgeval** | base case (30×) | Nieuw in PGM2 week 3; niet *base case*. Zie *Basisgeval en recursief geval* hieronder. Vastgesteld door de vakdeskundige op 30 september 2026, bij de poort van #332 (VP2) |
| Het geval met de recursieve aanroep | **recursief geval** | recursieve case (6×), recursie case (3×), recursive case (6×) | Nieuw in PGM2 week 3. Vastgesteld door de vakdeskundige op 30 september 2026, bij de poort van #332 (VP2) |
| Bij elk element twee keuzes uitproberen, het gebruiken of het laten liggen, met twee recursieve aanroepen | **use it or lose it** | forget it (in `11a` tot #335) | Nieuw in PGM2 week 4; Engels, zie *Engelse termen die we niet vertalen*. De twee keuzes heten *use it* en *lose it*, in code `use_it` en `lose_it`; *forget it* vervalt. Vastgesteld door de vakdeskundige op 2 oktober 2026, bij de poort van #335 (VP8) |
| Een functie zonder naam, opgeschreven met het sleutelwoord `lambda` | **lambda-functie** | - | Nieuw in PGM2 week 4; niet *lambda-expressie* en niet *anonieme functie*. Het sleutelwoord zelf heet `lambda`, in code-opmaak. Vastgesteld door de vakdeskundige op 2 oktober 2026, bij de poort van #335 (VP8) |
| Een functie aan een andere functie geven, die haar zelf aanroept | **functie als argument**, met het werkwoord **meegeven** | - | Nieuw in PGM2 week 4. Voor de functie achter `key=` is er geen aparte term. Vastgesteld door de vakdeskundige op 2 oktober 2026, bij de poort van #335 (VP8) |
| Melding bij een fout | **foutmelding** | error, exception, uitzondering | Voor het Python-mechanisme: `exception` |
| Plek waar bestanden in staan | **directory** | map (1×), folder (9×) | Geteld in `source/`; zie hieronder |
| De eerste regel van een functie | **signatuur** | signature (4×) | Vastgesteld door de vakdeskundige op 10 september 2026 |
| Uitdrukking die waar of onwaar is en bepaalt of een blok draait | **conditie** | voorwaarde (14×) | Vastgesteld door de vakdeskundige op 15 september 2026 |
| String waarin Python waarden invult, met een `f` vóór de aanhalingstekens | **f-string** | - | Zonder concurrent in `source/`. Verplichte PGM1-stof in basis week 5 sinds #378; zie het besluit *F-strings en uitvoer* in `curriculum/uitgangspunten.md`, vastgesteld door de vakdeskundige op 20 oktober 2026. Zie *F-string, interpolatie en formaatspecificatie* hieronder |
| Het invullen van waarden in een string | **interpolatie** | - | Het eenvoudige geval heet in `curriculum/leerlijn.md` en `curriculum/uitgangspunten.md` *eenvoudige f-stringinterpolatie*. Zie *F-string, interpolatie en formaatspecificatie* hieronder |
| De notatie achter de dubbele punt tussen de accolades, zoals `>4` in `f"{day:>4}"` | **formaatspecificatie** | - | Niet *formatcode*, *opmaaknotatie* of *formaatcode*, en *datumcodes* is geen synoniem maar een specifiek geval. Vastgesteld door de vakdeskundige op 21 oktober 2026, bij #378. Zie *F-string, interpolatie en formaatspecificatie* hieronder |
| Aanroepbare programmeerbouwsteen | **functie** | - | Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Eén gebruik van een functie | **aanroep** | functie-aanroep | Naast het werkwoord aanroepen. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Opgeslagen gegevens of instructies | **bestand** | - | Werkomgeving al in de voorbereiding; bestandsverwerking in PGM1 week 6. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Naam die een waarde of object aanwijst | **variabele** | - | Zie verwijzing; geen doosmodel. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Soort Python-waarde of -object | **type** | - | Niet de bestandsoort. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Teken of woord voor een bewerking | **operator** | - | Operator overloading is het eigen gedrag geven aan een operator. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Opzoeksleutel van een dictionary | **sleutel** | - | Nieuw in PGM2 week 1; niet de algemene betekenis van sleutel. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Python-verzameling zonder duplicaten | **set** | - | Nieuw in PGM2 week 1; het type heet `set`. Niet een set instructies. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Stappenplan voor een probleem | **algoritme** | - | PGM1 week 1; algoritmeontwerp is het ontwerpen daarvan. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Tekst in code die niet wordt uitgevoerd | **commentaar** | - | Een docstring beschrijft een functie, klasse of module en is niet hetzelfde als commentaar. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Naam in een functiedefinitie | **parameter** | - | Een argument is de waarde die bij de aanroep wordt meegegeven; PGM1 week 3. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Importeerbare Python-eenheid | **module** | - | PGM1 week 3; niet een onderwijsmodule. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Uitdrukking die een waarde oplevert | **expressie** | - | Onderscheid van statement. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Instructie in een programma | **statement** | - | Kan een expressie bevatten; ook in `if`-statement. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Onveranderbare geordende reeks | **tuple** | - | Het type heet `tuple`; PGM1 week 7. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Functie die Python direct aanbiedt | **ingebouwde functie** | - | Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Waarde waar of onwaar | **boolean** | - | Het type heet `bool`; niet hetzelfde als een conditie. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Een naam binden aan een waarde | **toekenning** | - | Onderscheid van vergelijken. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Waarde waarop een bewerking terugvalt | **standaardwaarde** | - | Dictionary-get gebruikt dit al in PGM2 week 1. Standaardwaarden van parameters komen in PGM2 in week 6; deze week geldt niet voor de algemene term. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Waarde die een functie teruggeeft | **returnwaarde** | - | Naast het werkwoord teruggeven; PGM1 week 3. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Een constructie binnen een andere constructie | **genest** | - | Bijvoorbeeld een geneste lus, lijst of comprehension; al PGM1. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Afhankelijk van een conditie | **conditioneel** | - | Bijvoeglijk gebruikt; geen vervanging voor het zelfstandig naamwoord conditie. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Expressie die afhankelijk van een conditie een waarde kiest | **conditionele expressie** | - | Nieuw in PGM2 week 2. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Functie voor een deelprobleem | **hulpfunctie** | - | Geen andere soort Python-functie. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Geval aan een relevante grens van probleem of controle | **randgeval** | - | Niet ieder foutgeval. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Attribuuttoegang via methoden | **property** | - | Nieuw in PGM2 week 5; onderscheiden van attribuut. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Schrijfkant van een property | **setter** | - | Nieuw in PGM2 week 5. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Gegevens van één functieaanroep in het uitvoeringsmodel | **frame** | - | PGM1 week 3; niet nieuw bij recursie. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Stapel frames in het uitvoeringsmodel | **stack** | - | PGM1 week 3; niet iedere abstracte stapel. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Geheugengebied buiten de stack in de figuuruitleg | **heap** | - | PGM1 week 3. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Startfunctie in het onderwezen programmaschema | **main-functie** | - | PGM1 week 3; Python verplicht deze startfunctie niet. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Gegevens die een programma ontvangt | **invoer** | input | Python-code zoals `input()` blijft staan. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Resultaat dat een programma oplevert of toont | **uitvoer** | output | Niet het werkwoord uitvoeren of iedere returnwaarde. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Vormregels van de programmeertaal | **syntaxis** | syntax | Beoordeel syntax highlighting als Engelse werkomgevingsaanduiding in context. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Notebookcel met controles | **testcel** | - | Niet iedere codecel. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Werkomgeving waarin commando’s worden ingevoerd | **terminal** | - | Niet hetzelfde als shell; voorbereiding. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Route naar een bestand of directory | **pad** | - | Niet een algoritmisch pad; voorbereiding. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Het teken `{` of `}` | **accolade** | - | De betekenis volgt uit dictionary-, set- of f-stringcontext. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Achtervoegsel van een bestandsnaam | **extensie** | - | Niet een software-uitbreiding; voorbereiding. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Document met tekst- en codecellen | **notebook** | - | Niet vertalen naar notitieboek. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |
| Teken voor een regelovergang | **newline** | - | Geen visuele regelomloop of alinea; PGM1 week 6. Vastgesteld door de vakdeskundige op 13 november 2026; zie *Aanvulling bij #492* hieronder. |

## Aanvulling bij #492

De vakdeskundige gaf op 13 november 2026 letterlijk “akkoord” op
[D1: termkeuzes](https://github.com/hanze-hbo-ict/programmeren/issues/492#issuecomment-6862557032)
en [D2: introductieweken en markerstrategie](https://github.com/hanze-hbo-ict/programmeren/issues/492#issuecomment-6862581367).
De nieuwe rijen hierboven voeren deze afspraken uit. Gewone cursuswoorden en
opgavewoorden worden niet toegevoegd. De bestaande objectrij blijft gelden:
*instantie* is toegestaan om een object als exemplaar van een klasse te benoemen.
Eerder gebruik verandert geen introductieweek; het bestaande onderdompelingsbesluit
in `curriculum/uitgangspunten.md` blijft gelden.

## Lijst en list

Gebruik **lijst**, behalve als het specifiek over het Python-type `list` gaat.
Schrijf ook **lijsten** en **lijst van lijsten**; zet het Python-type in
code-opmaak. De vaste term *list comprehension* blijft onder het bestaande
besluit van 30 september 2026 bij #326 vallen; zie *Engelse termen die we niet
vertalen*.

De vakdeskundige besloot op [28 oktober 2026](https://github.com/hanze-hbo-ict/programmeren/issues/439#issuecomment-6472034480), met de volgende uitspraak en reden:

> Mijn besluit is dat 'lijst' de te gebruiken term is, behalve als het specifiek over het Python-type gaat. De reden hiervoor is dat 'lijst' in de IT-context een leenvertaling (calque) van 'list' is en het dus onnatuurlijk is om in lopende tekst over een 'list' te spreken

## Staat, en state machine

Voor het begrip zelf schrijven we **staat**. Week 1 noemt hetzelfde ding nu
*staat*, *state* en *toestand* in drie opeenvolgende documenten; dat wordt één term.

**Maar het model heet een state machine, niet een toestandsmachine.**
*Toestandsmachine* is een redelijke vertaling, maar de voorkeur van de
vakdeskundige gaat uit naar de Engelse term omdat die in het vakgebied gangbaarder
is. Dat is precies het geval waarvoor regel 2 hierboven bestaat: we vertalen niet
wat in het vak Engels heet. Vastgesteld op 2 september 2026.

Waarom *lus* wél de samenstelling stuurt en *staat* niet: elke term wordt op zijn
eigen gangbaarheid gewogen, volgens regel 1 en 2 hierboven. *Begrensde lus* is
gangbaar Nederlands, *toestandsmachine* niet. Kom je een samenstelling tegen die
hier niet staat - *state diagram*, *staatovergang* - weeg haar dan zo, en voeg haar
toe.

`curriculum/leerlijn.md` en `curriculum/uitgangspunten.md` schreven
*toestandsmachine* op drie plekken; dat is bij dit besluit meteen rechtgezet.
In `source/` moet de term nog één worden. **Bij de poort van #168 is besloten** dat
week 1 en de twee Picobot-supportbestanden meegaan naar *staat*, en dat de
Picobot-syntaxis dat ook doet: `HuidigeToestand ... NieuweToestand` wordt
`HuidigeStaat ... NieuweStaat`. Dat zijn Nederlandse plaatshouders in een sjabloon;
de werkelijke simulatorinvoer is `0 xxxS -> N 0` en die verandert niet.

`source/projects/picobot.md` blijft voorlopig *toestand* schrijven. Dat bestand
hoort bij PGM2 en krijgt een eigen werkitem; tot dan is het een bekende afwijking.
Hetzelfde geldt voor `lectures/5a_geneste_lus.ipynb` en `problems/7_extra.md`, die
het begrip in een andere betekenis gebruiken; die liften mee met de herziening van
hun eigen week.

De officiële formulering van leeruitkomst **A5** is Engels: *"Student ontwerpt
finite state machines voor eenvoudige talen"* (`curriculum/leeruitkomsten.md`).
Schrijf dus *finite state machine* waar het de leeruitkomst betreft, niet "eindige
state machine".

## Verzamelvariabele

De variabele die je vóór een lus een startwaarde geeft en in de lus bijwerkt, en
die na afloop het antwoord bevat. Vastgesteld door de vakdeskundige op 2 september
2026.

**Waarom niet *telvariabele*.** Die naam past op één geval: een getal dat omhoog
telt. Hetzelfde patroon bouwt net zo vaak een lijst op waar elementen aan worden
toegevoegd, of een string, of een grootste-tot-nu-toe. Tellen is één soort
verzamelen, niet andersom, dus de bredere naam is de juiste.

De term staat in `source/lectures/4a_lussen.ipynb` (het lusrecept), in
`source/practicals/4_python_bat.md` en nu ook in de week 4-uitwerkingen.

## Lusvariabele, luswaarde en teller

Een **lusvariabele** is een variabele die in de lus opeenvolgende waarden krijgt.
De **luswaarde** is de waarde van die variabele tijdens één doorgang.
Een **teller** is een variabele die een aantal bijhoudt. Een lusvariabele dient
soms als teller, maar deze woorden zijn geen algemene synoniemen. De tellers
voor streeppatronen in `source/solutions/5a_ascii_art.ipynb` zijn bijvoorbeeld
geen lusvariabelen. Het bestaande beleid voor de ongebruikte variabele `_`
blijft gelden; zie *Wanneer een korte index* in de codeconventies.

Vastgesteld door de vakdeskundige op 28 oktober 2026, [C4 van #445](https://github.com/hanze-hbo-ict/programmeren/issues/445#issuecomment-6466878171), punt 8.

## Begrensde en onbegrensde lus

Een lus is een **vorm van** herhaling, niet een synoniem ervoor. Daarom schrijven
we **begrensde lus** en **onbegrensde lus**, en niet *begrensde herhaling*. Bij een
`for` ligt het aantal herhalingen vast voordat de lus begint; bij een `while`
levert de schrijver het stopmoment. Vastgesteld door de vakdeskundige op 2
september 2026.

Dat sluit aan op de regel in de tabel hierboven - wij schrijven *lus* en niet
*herhaling* - en op `curriculum/leeruitkomsten.md`, waar PGM2 P1 luidt: *"Student
past begrensde en onbegrensde **lusconstructies** toe."* De bindende laag zegt dus
al lus; alleen `curriculum/leerlijn.md` en het college van week 4 schreven een tijd
lang *herhaling*, en dat is rechtgezet.

Wat er in geen geval mag staan is *oneindige herhaling* voor `while`. Die
formulering is uit CS5 overgeërfd, is onjuist - een `while` is niet oneindig, het
aantal herhalingen ligt alleen niet vooraf vast - en zij is bij de herziening van
week 4 verwijderd.

## Compositie en functiecompositie

Twee begrippen met hetzelfde woord erin. *Functiecompositie* hoort bij PGM1
week 7 en gaat over functies; **compositie** hoort bij PGM2 week 5 en gaat over
objecten: een object dat andere objecten als onderdeel heeft, zoals `Party` met
zijn `Creature`-objecten in `practicals/12_creatures`. Vastgesteld door de
vakdeskundige op 23 september 2026.

**Schrijf *functiecompositie* altijd voluit**, nooit afgekort tot *compositie*.
Anders betekent hetzelfde woord in week 5 twee dingen. Toen dit besluit viel,
schreef `lectures/12a_objecten.ipynb` in zijn terugblik twee keer *compositie* of
*composities* waar het functiecompositie bedoelde; dat is rechtgezet in
werkitem #268.

## Overerving

Vastgesteld door de vakdeskundige op 24 september 2026, bij de poort van #270.
De woorden van de leerlijn worden de termen: *overerving*, *subklasse*,
*superklasse* en *(een methode) overschrijven*, naast *polymorfisme* en *duck
typing*. *Klasse* is al vastgesteld, dus de samenstellingen volgen het
Nederlandse woord en niet *subclass* of *override* uit `curriculum/practicum-oop.md`.

**Tussenklasse wordt geen term.** Een klasse als `Beast` in het practicum, die
tussen `Creature` en `Dragon` staat, is subklasse en superklasse tegelijk, en zo
schrijft het materiaal het ook. **Basisclass wordt superklasse**: die vorm stond
twee keer in de discussievragen van sessie 2 van `practicum-oop.md`.

**Is een blijft gewone taal**, net als *heeft* bij compositie, waar
*heeft-een-relatie* al is afgewezen: "een draak is een wezen", niet "een
is-een-relatie". Het materiaal zet overerving en compositie tegenover elkaar met
die twee gewone werkwoorden, in `lectures/13b_polymorfisme.ipynb`, de basisopgave
en het practicum van PGM2 week 6.

## Directory, map, folder

Drie woorden voor hetzelfde ding, en ze stonden niet netjes gescheiden per
hoofdstuk maar door elkaar, tot in één zin toe: *"staan ze in een map, ook bekend
als een folder of een directory"*.

**Directory wint**, en het doorslaggevende argument is niet vaktaal in het
algemeen maar dat de commando's het zelf spellen. `pwd` is *print working
directory*, `cd` is *change directory*. Wie "map" leert, moet die vertaling zelf
maken bij elke foutmelding en elke `--help`.

**Folder vervalt.** Dat is de enige van de drie zonder achterban: de Nederlandse
Verkenner zegt het niet, de commando's zeggen het niet, en in het Nederlands is
het bovendien dubbelzinnig, want een folder is ook een reclamefoldertje.

**Map krijgt één overbrugging.** Dat is wél wat de student in zijn eigen
Verkenner ziet staan, dus dat verschil hoort één keer benoemd te worden:

> Wat Verkenner een map noemt, heet in de terminal een directory.

Daarna consequent *directory*, ook in de koppen.

Hier komt **geen hook op**, anders dan bij de andere mechanische regels. Er
blijven vijf legitieme uitzonderingen staan: de knop `MAP` in de
Picobot-omgeving, de glowscript-URL's in `projects/vpython.md`, de overbruggende
zin hierboven, en de bestandsnamen `folders.png` en `finder_folders.png`. Een
hook met vijf uitzonderingen leert auteurs vooral hem te omzeilen. Dit is werk
voor de veegronde van de eindredacteur, die terminologie toch al meet.

## Basisgeval en recursief geval

Vastgesteld door de vakdeskundige op 30 september 2026, bij de poort van #332
(VP2). Een recursieve functie heeft een **basisgeval**, waarin ze zichzelf niet
aanroept, en een **recursief geval**, met de **recursieve aanroep**. Een functie
kan van beide meer dan één hebben.

De aanbeveling was *base case*, volgens regel 2 hierboven: in `source/` stond
*base case* 30 keer tegen *basisgeval* 3 keer, gemeten op `bfcdeff`. De
vakdeskundige koos het Nederlandse woord.
De tegenhanger stond er als *recursieve case*, *recursie case* en *recursive case*,
samen 15 regels in de twee colleges van week 3; die basterdvormen vervallen.

**Waar *base case* nog staat.** Alleen in het bevroren oefententamen met zijn
uitwerking, `solutions/PGM2_examen.ipynb`; dat zegt *base case* tot zijn eigen
herziening. Dat is een bekende afwijking. Het college over de knapzak en
`problems/opdrachten/caesar_op_orde/index.md`, die bij #332 ongewijzigd naar
week 4 verhuisden, zijn in #335 herzien en zeggen nu *basisgeval*; het college heet
sindsdien `lectures/11a_use_it_or_lose_it.ipynb`. De Caesar-inhoud staat sinds #481 in
`problems/11_extra.ipynb`, deel *Caesar op orde*, met dezelfde begrippen.

## F-string, interpolatie en formaatspecificatie

Drie termen bij één onderwerp. Met #378 is de f-string verplichte stof in PGM1
basis week 5, en de notatie voor de opmaak heeft sinds 21 oktober 2026 één naam.
Alles wat deze sectie telt of uitputtend noemt, is gemeten op `7b38f84f`.

**Formaatspecificatie is de term.** *Formatcode*, *opmaaknotatie* en *formaatcode*
zijn het niet. Vastgesteld door de vakdeskundige op 21 oktober 2026, bij #378.
Twee redenen horen bij dat besluit, want ze gaan anders verloren: de term sluit aan
bij wat Python zelf *format specification* noemt, en hij stond al in
`curriculum/leerlijn.md` door het poortbesluit van #393. Wie hier opnieuw een
woord kiest, maakt een wissel die al gemaakt is.

**Datumcodes is geen synoniem maar een specifiek geval**: de codes `02d` en `04d`
waarmee een datum met voorloopnullen werd uitgeschreven. Die staan sinds #393
nergens meer in het boek - de vier formaatspecificaties die er nog staan zijn `>4`
en `>6` in `problems/5_basis.ipynb` - dus *datumcodes* is niet de naam voor de
notatie in het algemeen. Zie het besluit *F-strings en uitvoer* in
[`curriculum/uitgangspunten.md`](../curriculum/uitgangspunten.md).

**In de studenttekst blijft de term bewust weg.** `curriculum/leerlijn.md` legt
vast dat PGM1 eenvoudige interpolatie levert *zonder formaatspecificatie*; de term
daar invoeren zou een begripsstap toevoegen die het curriculum niet wil. Het
optionele kopje over kolommen uitlijnen in `problems/5_basis.ipynb` wijst daarom
met *deze opmaak* en *deze codes* naar de notatie in plaats van haar te benoemen.
Dit is de enige term in de tabel hierboven die auteurs bindt zonder dat het
materiaal haar gebruikt.

**Waar de drie termen staan.** Verandert een vindplaats - komt er een bij of valt
er een weg - dan hoort dit hermeten, geijkt op de getallen hieronder.

- *F-string* staat twaalf keer in `source/`: zes keer in `problems/5_basis.ipynb`,
  twee keer in `practicals/13_creatures.md`, en één keer in
  `solutions/5_basis.ipynb`, `problems/13_opstap.ipynb`,
  `solutions/12_opstap.ipynb` en `lectures/12b_data_object.ipynb`. De constructie
  zelf - een kleine `f` voor een aanhalingsteken - staat er 95 keer, in 26
  bestanden; dat is de constructie en niet de term. Meet haar
  hoofdlettergevoelig, op de gedecodeerde celinhoud en niet op de ruwe JSON,
  waar het aanhalingsteken van de cel vlak vóór een `f` kan staan, en sla een
  aanhalingsteken vlak vóór de `f` over, anders tellen de letterlijke `"F"` en
  `"f"` uit het stringmateriaal mee.
- *Interpolatie* staat één keer in `source/`, in `problems/5_basis.ipynb`, waar het
  begrip wordt ingevoerd. Verder in `curriculum/leerlijn.md`,
  `curriculum/uitgangspunten.md` en `conventies/codeconventies.md`.
- *Formaatspecificatie* staat niet in `source/`, om de reden hierboven, maar in de
  bindende laag: in `conventies/codeconventies.md` en
  `curriculum/uitgangspunten.md` onder *F-strings en uitvoer*, en in
  `curriculum/leerlijn.md` onder *Wat een week aan een latere week aflevert*.
  Daarbuiten noemt alleen het gesloten archief `onderzoek/metingen.md` hem nog.

## Uitwerking en antwoord

Gebruik **Uitwerking** als rubriek voor één aangeboden aanpak of uitgewerkt
antwoord, en **Uitwerkingen** voor een verzameling daarvan. Dit geldt ook voor
paginakoppen en navigatietitels. **Antwoord** blijft de rubriek voor een kale
antwoordwaarde zonder aanpak. Deze afspraak gaat over rubrieken; gewone woorden
als *oplossing* en *antwoord* in lopende tekst worden op hun functie beoordeeld.

De bestaande foutieve voorstellen `Uitwerking A` tot en met `Uitwerking G` in
de debugopgave houden hun letters; zie *De nummering* hieronder. De
`Opgave N`-uitzondering voor de vier oefententamens blijft gelden. De nieuwe
rubrieknaam geldt ook voor de titels van beide tentamenuitwerkingen; hun inhoud
blijft ongewijzigd. Het bij #440 voorlopig behouden `Oplossingen` valt onder deze
nieuwe afspraak; #440 blijft afgerond.

De vakdeskundige antwoordde op 29 oktober 2026 op het concrete
[C2-voorstel van #443](https://github.com/hanze-hbo-ict/programmeren/issues/443#issuecomment-6494857766):

> Ja, eens

Dit besluit is vastgelegd in
[C4 van #443](https://github.com/hanze-hbo-ict/programmeren/issues/443#issuecomment-6494927140).

## Opgave, opdracht, stap

Deze woorden liepen door elkaar: hetzelfde soort taak heette in het ene bestand
`Opgave` en in het andere `Opdracht`, en de bestanden onder `problems/` heetten
allebei. Vastgesteld door de vakdeskundige op 8 september 2026 met
werkitem #178: elk woord heeft één taak.

| Term | Betekenis |
|---|---|
| **college** | Het materiaal onder `lectures/` |
| **practicum** | Het materiaal onder `practicals/` |
| **opgave** | Het artefact: een bestand onder `problems/`, en de rubriekkop die naar zulk materiaal verwijst |
| **opdracht** | Een genummerde taak *binnen* een document, die op zichzelf staat |
| **stap** | Een genummerde taak *binnen* een document, die voortbouwt op de vorige |

Opgave is dus het artefact; opdracht en stap zijn de taken erin, en het verschil
tussen die twee is of de taak op de vorige voortbouwt. Dat sluit aan op
[schrijfwijzer.md](schrijfwijzer.md), *De vorm van een opgave*, dat om genummerde
stappen vraagt.

`problems/3_basis` gebruikt beide woorden in één bestand: `## Stap 1` tot en met
`## Stap 6` bouwen samen één programma op, en de `### Opdracht` daarna bouwt daar
niet op voort. Dat de schrijfwijzer juist dat bestand als model aanwijst en dat
het onder deze regel klopt zonder te worden aangepast, is het bewijs dat de regel
dit materiaal beschrijft in plaats van eraan wordt opgelegd.

**Werkcollege is geen term.** De bijeenkomst met het materiaal onder
`practicals/` heet *practicum*, net als dat materiaal zelf. *Werkcollege* is een
afgewezen variant: tot dit besluit gebruikten het materiaal en
`curriculum/uitgangspunten.md` dat woord voor dezelfde bijeenkomst, en heette de
bijeenkomst met de opgaven *practicum*. Vastgesteld door de vakdeskundige op
9 oktober 2026, bij de bespreking van #375; vastgelegd met #380. Het model van de
week staat in `curriculum/uitgangspunten.md`, *Drie bijeenkomsten per week*.

### Waar de regel over gaat

**De regel bindt koppen en labels, niet de lopende tekst.** Een label is de
genummerde commentaarregel boven de cel die de student invult; die telt mee,
want het onderscheid zit in de taak en niet in de opmaak. Een zin als *"de
opdracht is om een conditionele statement te schrijven"* is geen overtreding, en
`source/` staat er vol mee.

**Eén ding in de lopende tekst telt wél: een document mag zichzelf niet van soort
veranderen.** Een practicum dat schrijft *"In deze opgave ga je..."* noemt
zichzelf iets wat het niet is. Negen practicumbestanden doen dat nog, samen elf
keer; dat is een eigen werkitem en niet met #178 rechtgezet.

### Welke vormen blijven staan

Beide woorden staan hieronder uitputtend opgeschreven, met vindplaats. Wie een
vorm tegenkomt die er niet bij staat, heeft een taak gevonden die nog de oude
naam draagt - of een vindplaats die sinds deze lijst is bijgekomen, en dan hoort
zij hier bij.

**`Opgave`** komt nog in twee vormen voor, en in geen enkele genummerde:

- **`Opgaven` als rubriekkop, ook buiten `course/`.** Hij staat boven een
  *verzameling* en niet boven één taak - hetzij boven een reeks opgavebestanden,
  hetzij boven een reeks taken binnen één bestand. Vijftien vindplaatsen:
  `# Opgaven` in `course/opgaven_2` tot en met `opgaven_14`, en `## Opgaven` in
  de oefenbestanden `extra/practice/2_list_comprehension.ipynb`, dat met #333 is
  teruggezet, en `extra/practice/1_recursie.ipynb`, dat met #338 is teruggezet.
  Hermeten bij #338 en geijkt op de veertien van vóór die terugzetting. Tot #332
  stond `## Opgaven` ook in `problems/10_recursie_basis.ipynb`; de basis heeft
  sindsdien stappen.
- **Een ongenummerde `### Opgave`, *binnen* een bestand onder `problems/`.** Dat
  is één opgave die uit meer dan één taak bestaat en zelf geen nummer draagt; hij
  staat er binnen en niet boven. Eén vindplaats: de debugopgave in
  `problems/2_opstap.ipynb`.

**`Opdracht`** komt in drie vormen voor:

- **`Opdracht N`, genummerd**, als kop of als label. Dat is de hoofdvorm en de
  tabel hierboven dekt haar.
- **`Opdrachten` als rubriekkop**, boven een reeks taken in een college of een
  practicum. Dertig vindplaatsen, alle `## Opdrachten`, gemeten bij #332 en
  hermeten bij #102, dat `practical_7.md` toevoegde, en bij #335:
  alle veertien `course/practical_N.md`, en verder
  `lectures/1a_intro_programmeren.md`, `2a_var_con.ipynb`,
  `2b_strings_en_lists.ipynb`, `8a_datastructuren.ipynb`, `8b_taalmodel.ipynb`,
  `9a_list_comprehensions.ipynb`, `9b_dict_en_set_comprehensions.ipynb`,
  `10b_recursief_ontwerpen.ipynb`, `11a_use_it_or_lose_it.ipynb`,
  `11b_functie_als_argument.ipynb`, `12a_objecten.ipynb`, `13a_overerving.ipynb`,
  `13b_polymorfisme.ipynb` en `14a_operatoren_en_exceptions.ipynb`, en
  `practicals/2_sequenties_en_data.ipynb` en `3_fijne_functies.ipynb`. Hier
  stonden er zeventien, met `practical_11` als uitzondering omdat week 4 nog geen
  practicum had; dat heeft het sinds #332 wel. De colleges van PGM2 week 1, 2, 6
  en 7 ontbraken in die telling.
- **Een ongenummerde `Opdracht`-kop**, waar een document één taak draagt in
  plaats van een reeks. **Nummer die niet alsnog**: er is geen reeks om in mee te
  tellen, en `problems/2_basis.ipynb` heeft juist geen *Opdracht 4* - zie
  `handleidingen/week_2.md`. Zeven vindplaatsen, in drie kopvormen: `### Opdracht`
  in `practicals/2_rochambeau.ipynb`, `problems/2_basis.ipynb`,
  `problems/3_basis.ipynb` en `lectures/12b_data_object.ipynb`;
  `### Opdracht: een vraag voor de dagkoers` in `problems/5_basis.ipynb` en in
  zijn uitwerking `solutions/5_basis.ipynb`; en `## Opdracht` in
  `practicals/4_python_bat.md`.

Wat níet blijft is een **genummerde** `Opgave N`, of dat nu een kop is of een
label. Dat is een opdracht.

### De nummering

**Een kaal cijfer, doorlopend binnen de reeks.** Dus geen `1-A`, geen `2b`, en
geen herstart halverwege een reeks. Eén document mag meer dan één reeks dragen:
`Stap 1` tot en met `6` gevolgd door `Opdracht 1` tot en met `3` zijn twee
reeksen en geen herstart.

**Een uitwerkingskop spiegelt de opgavekop die hij oplost: hetzelfde nummer, geen
letter.** Deelvragen staan in de lopende tekst, precies zoals in de opgave.
Daarmee is de regel toetsbaar: elke werkeenheidkop in `solutions/` heeft een
tegenhanger met hetzelfde nummer in het bestand dat hij uitwerkt - een kop, of het
genummerde label boven de cel die de student invult. Dat is lang niet altijd een bestand onder `problems/`:
`solutions/4_midterm` werkt `lectures/4b_midterm` uit, en acht uitwerkingen werken
een practicum uit: `2_rochambeau`, `2_sequenties_en_data`, `3_fijne_functies`,
`4_python_bat`, `5a_ascii_art`, `5b_boter_kaas_eieren`, `7a_text_genereren` en
`8a_text_genereren`.

Die tweede vorm is er één en niet meer: `practicals/2_sequenties_en_data.ipynb`
draagt zijn tien taken als `# Opdracht N:` boven de codecel waarin de student
werkt, terwijl de uitwerking ze als kop draagt. Dat practicum is niet fout maar
anders gebouwd, en de regel beschrijft het materiaal.

**Eén uitzondering, en zij hoort hier te staan en niet in een oplevering.**
`problems/2_opstap.ipynb` en `solutions/2_opstap.ipynb` dragen `Uitwerking A` tot
en met `Uitwerking G`: zeven **foutieve** voorstellen bij één ongenummerde
opgave, de debugopgave. Er is geen nummer om te spiegelen. Nummeren zou bovendien
misleiden - `Uitwerking 1` naast `Opdracht 1` in hetzelfde document leest als "de
uitwerking van opdracht 1" - en zeven identieke koppen leveren juist de
`idN`-ankers op die Sphinx bij een titelbotsing genereert: een anker dat niets
zegt en bij de volgende wijziging verspringt. Zonder deze zin leest de regel als
een verbod dat het eigen modelbestand overtreedt.

**Een tentamenvraag is geen van drieën.** De vier oefententamens houden daarom
hun `Opgave N`-koppen; zie de reikwijdteregel in
[conventies.md](conventies.md).

`Opdracht N` → `Stap N` is met werkitem #178 **niet** doorgevoerd. Dat
vraagt per bestand een oordeel over voortbouwen versus losstaan, en dat oordeel is inhoud; het
gebeurt bij de herziening van de week.

## De drie opgaveniveaus

De niveaus heten **opstap**, **basis** en **extra**, en een vierde naam is er
niet. Dat geldt voor de bestandsnamen onder `problems/` en `solutions/`, voor de
titel in het notebook, voor de inhoudsopgave en voor de lopende tekst.

Wat elk niveau *bedoelt* staat in
[`curriculum/uitgangspunten.md`](../curriculum/uitgangspunten.md); welke week
welk niveau *hoort te hebben* in
[`curriculum/leerlijn.md`](../curriculum/leerlijn.md).

## Woorden die geen synoniem zijn

Een paar termen lijken op elkaar maar zijn het niet. Vervang ze niet
automatisch.

- **rij** betekent in dit materiaal meestal *reeks* of *horizontale lijn*, niet
  *lijst*: "drie op een rij", "de Rij van Conway", "de rijen en kolommen van het
  bord". Van de 153 gevallen slaan er 20 op een rij in een tweedimensionale
  structuur en de rest op iets anders. Gebruik **lijst** voor het datatype en
  **rij** alleen waar het echt om een rij gaat.
- **tekst** is wat er in een string staat; **string** is het type.
- **parameter** staat in de functiedefinitie; **argument** is wat je meegeeft
  bij de aanroep.
- **handeling** is de algemene naam voor wat een functie met haar invoer doet;
  **berekening** is het bijzondere geval waarin die handeling rekenwerk is. De
  tekening bij `f(x) = 2x + 3` in `lectures/3a_functies` zet daarom *handeling*
  onder de accolade, terwijl de zin eronder `f(2) = 2 * 2 + 3` narekent en
  *berekening* schrijft: het algemene woord in de vorm, het bijzondere in het
  voorbeeld. `swap_ends(s)` verwisselt twee tekens en rekent niets uit, en is
  wel een handeling en geen berekening. Vervang het ene woord daarom niet
  automatisch door het andere.

## Engelse termen die we niet vertalen

`string`, `dictionary`, `integer`, `float`, `list comprehension`,
`dict comprehension`, `set comprehension`, `comprehension`, `recursie`,
`debuggen`, `commit`, `branch`, `assertion`, `docstring`, `index`, `slice`,
`slicing`, `duck typing`, `operator overloading`, `use it or lose it`.

*Dict comprehension*, *set comprehension* en het verzamelwoord *comprehension*
blijven Engels, net als *list comprehension*. Vastgesteld door de vakdeskundige
op 30 september 2026, bij de poort van #326 (VP2).

*Use it or lose it* blijft Engels, ook *use it* en *lose it* voor de twee keuzes.
Vastgesteld door de vakdeskundige op 2 oktober 2026, bij de poort van #335 (VP8).

*Slicing* blijft Engels naast *slice*. Vastgesteld door de vakdeskundige op
27 oktober 2026, naar aanleiding van het woord *slicing* in de PGM1-toets
(`solutions/PGM1_examen`, Opgave 6).

Introduceer zo'n term bij eerste gebruik kort in het Nederlands. Voor
eerstejaars is die ene toelichting nodig; daarna volstaat de term.
