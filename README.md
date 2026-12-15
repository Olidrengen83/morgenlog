# Morgenlog

En lille træningsdagbog til telefonen: styrke og løb i ét sted, med et samlet
billede af belastning og restitution — og en direkte vej videre til Claude, når
tallene skal fortolkes.

Ren HTML, CSS og JavaScript i én fil. Ingen server, ingen konto, ingen
byggeproces. Alt ligger i telefonens eget lager.

## Hvad appen gør

**I DAG** — parathedsscore (0–100) med den ene ting, det bedst betaler sig at
skrue på lige nu. Morgentjek på tyve sekunder. Dagens pas: styrkeøvelser med
sæt, gentagelser og vægt, eller en løbetur du lægger ind som fil.

**BALANCE** — akut mod kronisk belastning, formkurve, monotoni og strain, og
HRV og søvn tegnet op mod din egen 42-dages basislinje. Alle diagrammer har en
tabel med de samme tal.

**PLAN** — ugens skelet: Man Løb · Tir Styrke A · Ons Løb · Tor Styrke B ·
Fre Let · Lør Løb · Søn Fri. Byt rundt på dagene, eller vælg bare et andet pas
under I dag; appen regner på det, du faktisk lavede. »Let« er valgfri mobilitet
eller op til 20 min meget let løb og tælles med RPE 2. Styrke C er udgået af
planen — gamle C-pas står stadig i loggen som historik.

På løbedage viser I dag-fanen **løbeprotokollen**: fem trin fra 4 × 8 min
run/walk til 30 min sammenhængende, med sin egen lørdagsvariant. Trin skiftes
manuelt med pilene; kravet for at rykke op er to godkendte pas i træk med puls
under 145 og jævnt tempo. Oveni er der en **let uge**-knap: slået til tager den
ét interval af alle ture, uanset trin — på de sammenhængende trin er det
lørdagens run/walk-tillæg, der ryger.

Gåture og cykling logges med deres fulde AU, men tæller kun med kvart vægt i
akut:kronisk-regnskabet — de skal ses, ikke styre.

**LOG** — hvert pas med load, RPE og parathed den dag. Pas, uret har logget uden
øvelser, kan færdiggøres herfra.

**CLAUDE** — hele din status som struktureret tekst, klar til at kopiere. Eller,
med en API-nøgle, en samtale inde i appen hvor Claude automatisk får det hele
med.

## Sådan regner den

**Belastning** bruger sRPE-load: `minutter × anstrengelse (1–10)`. Det er den
eneste enhed, der kan lægge et styrkepas og en løbetur sammen. Anstrengelsen
kommer fra pulsen når den findes (via pulsreserven), ellers fra hvordan passet
føltes.

Derfra: akut belastning som 7-dages eksponentielt snit, kronisk som 28-dages.
Forholdet mellem dem er det tal, der bedst forudsiger overbelastning — 0,8–1,3
er hvor du gerne vil ligge. Monotoni (Fosters metode) fanger den anden fælde:
for mange middelhårde dage i træk.

**Parathed** vægter fem dele, hver målt mod dit eget rullende gennemsnit, ikke
mod en tabel: HRV (28 %), søvn (25 %), krop og hoved (17 %), belastningsbalance
(15 %) og hvilepuls (15 %). Mangler en måling, fordeles vægten på resten.
HRV og hvilepuls læses som 7-dages snit mod en 42-dages basislinje — enkeltdage
støjer for meget til at handle på.

**Alle slags pas tæller.** Gåture og cykling kommer med i den samlede
belastning som deres egen kategori (rav i diagrammet) — anstrengelsen regnes af
pulsen, så en rask gåtur og en hård cykeltur vejer det, de faktisk kostede.
Kun træninger logget som «Anden» uden genkendelig type springes over.

**Træningsfiler** (FIT, GPX og TCX) regnes ud i telefonen. Løb: distance,
bevægetid, tempo, kilometersplits, puls, kadence, stigning og afkobling — fart
pr. hjerteslag i anden halvdel mod første; over cirka 5 % kostede turen mere,
end tempoet siger. Styrke og andet indendørs uden GPS: varighed, puls og
forbrænding, og så taster du vægt og gentagelser, som er det eneste, uret ikke
kan måle. Hvor uret selv har regnet en total ud, vinder den over appens egen
udregning fra punktstrømmen.

## Så lidt manuelt arbejde som muligt

### Fuld automatik: Dropbox som bro

Den korteste vej fra træning til app: HealthFit lægger selv hver træning som
FIT-fil i Dropbox i sekundet, den er slut — og Morgenlog kigger selv i mappen,
hver gang appen åbnes, og henter nye filer. Ingen filvælger, ingen tryk.

Engangsopsætning (⚙ Data → «Automatisk import fra Dropbox» guider igennem):

1. Opret en app på dropbox.com/developers/apps (Scoped access → Full Dropbox),
   giv den `files.metadata.read` + `files.content.read`, og kopiér dens App key
   ind i Morgenlog. Det lyder teknisk, men er fem tryk — og nødvendigt, fordi
   Morgenlog ingen server har: din telefon taler direkte med din Dropbox.
2. Tryk «Forbind Dropbox» → log ind → Dropbox viser en kode → sæt den ind i
   appen. (Kode frem for omdirigering, fordi iOS ellers åbner Safari, som har
   sit eget lager adskilt fra hjemmeskærms-appen.)
3. Slå Dropbox-eksport til i HealthFit.

Appen finder selv mappen ved at lede efter FIT-filer, gemmer et fingeraftryk af
hver fil den har set (så intet hentes to gange), og tager kun de nyeste 90 filer
med i første omgang — historikken kommer fra Sundhed-eksporten. Nøglerne bliver
i telefonen; adgangen er læse-kun.

Genveje-appen bruges ikke: på afprøvede iOS-versioner nægter den at udlevere
træningens data (ingen egenskaber på variablen, ingen «Find træninger»-handling),
så den vej er droppet med vilje.

### Træninger (manuelt)

**Hurtigste vej til hele historikken: Apples egen eksport.** Health → dit
profilbillede → «Eksportér alle data» → udpak zip'en → læg `export.xml` ind
under ⚙ Data. Den indeholder ikke bare HRV, hvilepuls og søvn, men også alle
dine løbe- og styrkepas med varighed, puls, distance og forbrænding. Ét træk, og
både restitutionsbilledet og belastningskurven er på plads. Gang, cykling og
andet, appen ikke regner på, springes over og tælles, så du kan se det.

Bemærk: HealthFit *gemmer* ikke dine træninger. Den læser dem fra Apple Health og
laver filen i det øjeblik, du eksporterer — så der ligger ingen mappe med din
historik, og slår du auto-upload til, gælder det kun fremtidige træninger.

**Lad HealthFit lægge filerne af sig selv.** Settings → Auto Export → iCloud
Drive eller Dropbox. Så ender hver træning i mappen, uden at du rører den. I
appen under ⚙ Data trykker du på «Hent en hel bunke ind» og markerer alle
filerne på én gang: iOS' filvælger åbner direkte i mappen, appen sorterer dem på
dato, springer dem over den allerede kender, og udbygger et pas, du har tastet i
forvejen, med urets tal. FIT virker direkte — du behøver ikke skifte format.

**Eller lad en genvej gøre det.** Genveje → Automatisering → Personlig →
Træning → Når en træning slutter → Kør straks. Tilføj «Hent træninger» og
dernæst «Åbn URL» med adressen fra ⚙ Data:

```
https://…/index.html#ind=1&sport=styrke&start=[Startdato]&min=[Varighed]&puls=[Gnspuls]&kcal=[Energi]
```

Felterne i kantede parenteser erstatter du med variabler fra træningen. Til løb
sættes `sport=loeb`, og `&km=[Distance]` tilføjes. Så åbner Morgenlog med passet
lagt ind, og for styrke står den klar til, at du sætter flueben ved øvelserne.
Adressen ryddes efter læsning, og det samme pas kan ikke lande to gange.

Genvejen kender kun totalerne. Løbeturens splits, kadence og afkobling kommer
først med, når du henter selve filen — de to veje udelukker ikke hinanden, for
appen lægger urets fil oven i det pas, genvejen allerede har oprettet.

### Helbredsdata

Tre veje, alle under ⚙ Data:

1. **Health Auto Export** (nemmest). Sæt den til at eksportere HRV, hvilepuls og
   søvn som JSON eller CSV, og læg filen ind en gang om ugen.
2. **Apples egen eksport.** Health → profil → «Eksportér alle data» → læg
   `export.xml` ind. Den er stor, så det tager et øjeblik; appen læser den i
   bidder og henter kun de tre målinger.
3. **En simpel CSV** med kolonnerne dato, HRV, hvilepuls og søvn.

`export.xml` kan være hundredvis af megabyte. Appen læser den i skiver af 4 MB
med en strømmende UTF-8-afkoder, og klipper kun på steder, hvor ingen
`<Workout>` er halveret — så intet går tabt på skivegrænserne.

## Claude i appen

Under ⚙ Data kan du lægge en API-nøgle fra `console.anthropic.com` ind. Så går
kaldet direkte fra telefonen til Anthropic — der er ingen server imellem, fordi
der ikke er nogen server. Nøglen bliver på telefonen, og kun hvis du sætter
fluebenet; ellers ligger den i hukommelsen indtil appen lukkes.

Uden nøgle virker kopiér-og-indsæt lige så godt. Det er den samme tekst.

## De to pulstal

Maxpuls og hvilepuls bruges kun til at oversætte løbepuls til anstrengelse. Du
behøver ikke kende dem på forhånd. Når du har hentet træninger og helbredsdata
ind, foreslår appen selv begge tal under ⚙ Data: maxpulsen ud fra det højeste,
dine pas har vist (næsthøjeste, så snart der er tre pas, så én fejlmåling ikke
sætter den), og hvilepulsen som medianen af de seneste 30 morgener. Ét tryk på
«brug», og de står der.

Belastningen regnes forfra ved hver visning — der ligger ikke et fastfrosset
tal på det enkelte pas. Retter du tallene om en måned, bliver hele historikken
regnet om med det samme.

Den højest målte puls er et gulv, ikke et loft: man rammer sjældent sin sande
maxpuls til daglig. Sætter du den for lavt, ser alle løbeture lidt hårdere ud —
men konsekvent, og da akut/kronisk-forholdet sammenligner dig med dig selv,
flytter det næsten ikke på advarslerne. Det, der skævvrides, er balancen mellem
løb og styrke.

## Kør den

Læg filerne på en hvilken som helst statisk webserver — GitHub Pages virker
fint — og åbn siden på telefonen. Del → «Føj til hjemmeskærm», så opfører den
sig som en app og virker uden net.

Dine data ligger i browserens lokale lager. De overlever opdateringer af appen,
men ikke et telefonskifte eller en rydning af browserdata: tag en
sikkerhedskopi under ⚙ Data en gang imellem. Er Dropbox forbundet, lægger
appen selv en kopi derop cirka en gang om ugen (uden adgangsnøglerne) —
det kræver, at Dropbox-appen har tilladelsen `files.content.write`.

## Fremgang, milepæle og skadeslog

Balance-fanen har ud over maskinrummet tre blik fremad og bagud:

- **Aerob motor** — meter pr. hjerteslag på rolige ture (puls ≤ 85 % af max,
  mindst 3 km), vist som indeks med udgangspunkt 100. Stiger kurven, løber du
  hurtigere ved samme puls. Intervaller tæller bevidst ikke med.
- **Styrke: vægten på stangen** — skriv vægten med «kg» i øvelsesfeltet
  (f.eks. «16 kg»), så tegner appen kurven pr. øvelse af sig selv.
- **Månedsblik** — 12 ugers belastning som stakke i samme farver som
  dagsdiagrammet, med parathed og søvn pr. uge i tabellen under.

Loggen indleder med **milepæle**: bedste km, bedste 5 km i træk, længste tur
og største uge — læst ud af urets kilometertider.

Morgentjekkets ømhedsskala har fået **steder** (SI-led, lænd, hofte, knæ,
akilles, fod). Prik af, hvor det sidder, og Balance viser mønstret over 28
dage — med et særskilt varsel, når SI-leddet melder sig flere gange på to uger.

Holder du app-ikonet på hjemmeskærmen inde, tilbyder telefonen genveje direkte
til morgentjekket og Dropbox-synkroniseringen (hvor styresystemet understøtter
det — iOS ignorerer i skrivende stund manifest-genveje, dér virker
adresserne `#tjek=1` og `#sync=1` stadig).

## Kikseregnskab (`kiks/`)

En selvstændig lille app til energiregnskab: ti kiks om dagen (kan ændres
under Indstillinger). Opret dine egne punkter — f.eks. »Bustur til skole« —
med ikon og en normalpris i kiks. Under **I dag** trykker du på et punkt,
justerer prisen ved at trykke på kiksene eller med ±, og så trækkes kiksene fra. Punkter kan
også *give* kiks igen (hvil, pause). Går dagen i minus, vises de lånte kiks i
rødt. **Historik** viser de seneste 14 dage og hvilke punkter der koster mest.

Fanen **Ro** har øvelser, der giver ro på nervesystemet. Åndedræt:
firkantånding, fysiologisk suk, lang udånding og rolig rytme — med en kugle,
der vokser og falder som lungerne, tempo på en skyder og »hånd på maven« som
tilvalg. Krop: klem eller klap kroppen igennem, sted for sted, fra fingre til
tæer. Første gang appen åbnes, vises en kort vejledning i at bruge kiksene; den
kan hentes frem igen under kiksedåsen.

Åbn `kiks/` i browseren og føj den til hjemmeskærmen. Data ligger kun i
browserens lokale lager; tag en sikkerhedskopi under Indstillinger.
