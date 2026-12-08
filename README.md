# Soundser - Nem støjberegning for varmepumper ved skel

**Soundser** ([`soundser.dk`](https://soundser.dk)) hjælper VVS-installatører og husejere med at vurdere, om en luft-til-vand varmepumpe overholder Miljøstyrelsens vejledende støjgrænser ved skel — direkte på kortet ud fra danske matrikel- og bygningsdata.

![Soundser-eksempel](desktop.png)

---

## Sådan bruges Soundser i 4 enkle trin

### 1. Find ejendommen (Adresse eller GPS)
- Indtast adressen i søgefeltet øverst (f.eks. `Skovvej 10, Ballerup`) — eller tryk på **GPS-ikonet** ved siden af `Søg`, hvis siden er åben via mobiltelefon ude hos kunden.
- Soundser henter automatisk **matrikelskel** (blå stiplet linje) og **bygninger**.

### 2. Placer varmepumpen
- Klik tæt på den ønskede husmur på kortet.
- Varmepumpen **placeres automatisk 0,5 m vinkelret ud fra muren**, vender blæsretningen væk fra huset og forsøger at registrere nærliggende vægge.
- Du kan altid trække i markøren eller i drejehåndtaget (`↻`) for at finjustere placering og retning.

### 3. Sæt målepunkter, evt. i skel (`M1`–`M4`)
- Klik 1 til 4 steder i skellet eller mod naboen for at placere målepunkter (`M1`–`M4`).
- Kortet viser med det samme et farvekodet **støjkort**, sigtelinjer og en kompakt resultatlinje under kortet (f.eks. `M1: 28,6 dB` · `M2: 18,4 dB`).

### 4. Finjuster akustik og åbn rapporten
- Under **Akustik og placering** vælger du varmepumpemodel (f.eks. *Standard varmepumpe (53 dB)*) og trykker direkte på vægge (`Murværk`, `Træ`, `Absorbent`, `Åben`) og underlag (`Fliser`, `Træ`, `Grus`, `Græs`) for at afspejle forholdene på stedet.
- Resultaterne afspejles med det samme under beregningerne
- Tryk **Vis rapport** for at åbne en selvstændig rapport med kort, her har du mulighed for at ændre parametre, og f.eks indtaste det målte lydtryk fra pumpen. Afslut med **Udskriv / Gem som PDF**.

---

## Beregningsgrundlag
- **Udbredelsesmodel:** Vejledende akustisk overslagsberegning baseret på standard **halvkugleudbredelse**, kendt fra bl.a. **ISO 9613-2** kombineret med korrektioner for blæsretning, vægrefleksion/skærmning, underlagsdæmpning samt evt. `+5 dB` tillæg for tydelige toner/lavfrekvent støj.
- **Grænseværdier:** **Miljøstyrelsens vejledende støjgrænser** for boligområder (Dag `45 dB`, Aften `40 dB`, Nat `35 dB` — *Vejledning nr. 5/1984*).
- **Bemærk:** Beregningen er vejledende til hurtig projektering og placering og erstatter ikke en akkrediteret *Nord2000*-beregning eller *Miljømåling – ekstern støj*.
