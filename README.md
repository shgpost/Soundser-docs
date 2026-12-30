# Soundser - Nem støjberegning for varmepumper ved skel

**Soundser** ([`soundser.dk`](https://soundser.dk)) hjælper VVS-installatører og husejere med at vurdere, om en luft-til-vand varmepumpe overholder Miljøstyrelsens vejledende støjgrænser ved skel — direkte på kortet ud fra danske matrikel- og bygningsdata.

![Soundser hovedvisning med støjkort og akustikpanel](desktop.png)

---

## Sådan bruges Soundser i 4 enkle trin

### 1. Find ejendommen (Adresse eller GPS)
- Indtast adressen i søgefeltet øverst (f.eks. `Skovvej 10, Ballerup`) og tryk på **søgeikonet** — eller tryk på **GPS-ikonet**, hvis siden er åben på telefonen ude hos kunden.
- Soundser henter automatisk **matrikelskel** (blå stiplet linje) og **bygninger**.

### 2. Placer varmepumpen
- Klik tæt på den ønskede husmur på kortet.
- Varmepumpen **placeres automatisk 0,5 m vinkelret ud fra muren**, vender blæsretningen væk fra huset og registrerer nærliggende vægge.
- Samtidig sætter Soundser automatisk **`M1`** på det **mest støjramte punkt i skellet**. Punktet opdateres løbende, hvis du drejer pumpen eller ændrer vægge — indtil du selv flytter `M1`.
- Du kan altid trække i markøren eller i drejehåndtaget (`↻`) for at finjustere placering og retning.

### 3. Tilføj flere målepunkter (`M1`–`M4`)
- Klik på kortet for at tilføje ekstra målepunkter (`M2`–`M4`), eller træk i `M1` for at placere det manuelt.
- Støjkortet og status for **Dag / Aften / Nat** opdateres med det samme under **Beregnet ved målepunkter**.

### 4. Finjuster akustik og åbn rapporten
- Under **Akustik og placering** vælger du varmepumpemodel (f.eks. *Standard varmepumpe (53 dB)*), slår evt. **Natsænkning** eller **Landzone (40 dB)** til, og trykker direkte på vægge (`Murværk`, `Træ`, `Absorbent`, `Åben`) og underlag (`Fliser`, `Træ`, `Grus`, `Græs`).
- Tryk **Rapport & akustik-assistent** (eller **åbn rapport** over kortet) for at se beregningsdetaljerne, redigere parametre direkte, sparre med AI-assistenten og afslutte med **Udskriv / Gem som PDF**.

---

## Akustik-assistent (chat) og punkter på kortet

Inde i rapporten kan du teste tiltag — f.eks. en støjskærm, mur eller et skur — ved at klikke punkter direkte ind på kortet og henvise til dem i chatten:

1. **Marker punkter på kortet (`P1`, `P2` …):**
   Klik direkte på rapportens kort dér, hvor en mur, støjskærm eller et skur skal placeres (brug evt. `+` / `−` til at zoome ind først). Punkterne navngives automatisk `P1`, `P2`, `P3` osv. og vises med koordinater under kortet. Brug **Fortryd punkt** eller **Ryd punkter**, hvis du vil rette.
2. **Referer til punkterne i chatten:**
   Skriv i feltet under **Akustik-assistent (beta)** og referer direkte til punkterne, f.eks.:
   - `beregn 2m høj murværksmur mellem p1,p2`
   - `hvad hvis der står et 2,2 m højt skur mellem p1 og p2?`
   - `hvad bliver resultatet hvis varmepumpen er 5 dB mere støjsvag?`
3. **Deterministisk beregning og forslag:**
   Hvis der mangler oplysninger (f.eks. højde eller materiale), stiller assistenten et kort opfølgende spørgsmål. Derefter beregnes effekten deterministisk (inkl. afskærmning over fritstående mure og skure), og du får et før/efter-forslag med knappen **Anvend på rapport**.
4. **Indtegnes på kortet og kommer med i PDF:**
   Når du trykker **Anvend på rapport**, tegnes tiltaget (f.eks. `S1 (2,0 m)`) på kortet, dB-værdierne opdateres, og afsnittet **3. Supplerende scenarie & dokumentation** tilføjes. Både dine markerede punkter (`P1`, `P2` …) og det indtegnede tiltag bevares, når du vælger **Udskriv / Gem som PDF**.

![Rapport med markerede punkter P1 og P2 samt akustik-assistent](rapport-chat.png)

---

## Beregningsgrundlag
- **Udbredelsesmodel:** Vejledende akustisk overslagsberegning baseret på **halvkugleudbredelse** (kendt fra bl.a. **ISO 9613-2**) kombineret med korrektioner for blæsretning, vægrefleksion/skærmning, underlagsdæmpning samt evt. `+5 dB` tillæg for tydelige toner/lavfrekvent støj.
- **Fritstående skærme og skure (scenarier):** Beregnes i rapporten med **2D Maekawa-diffraktion (500 Hz)** ud fra den valgte højde og placering mellem de markerede punkter (`P1`, `P2` …).
- **Grænseværdier:** **Miljøstyrelsens vejledende støjgrænser** (*Vejledning nr. 5/1984*) for både:
  - **Boligområder:** Dag `45 dB`, Aften `40 dB`, Nat `35 dB`
  - **Landzone:** Dag `55 dB`, Aften `45 dB`, Nat `40 dB`
- **Bemærk:** Beregningen er vejledende til hurtig projektering og placering og erstatter ikke en akkrediteret *Nord2000*-beregning eller *Miljømåling – ekstern støj*.
