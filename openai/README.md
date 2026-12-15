# ov-nu.nl voor OpenAI

Op 15 december 2026 is versie 0.1.0 lokaal voorbereid voor Nederland. De uitgever is Cloud & Code Consulting. De dienst is gratis, zonder account of aankopen. De bestaande Claude-versie en de eerder opgeslagen privéversie zijn ongewijzigd.

## Beoordeling van de volledige opname

**15 december 2026 · 03:26 · 1852 × 1300 · zonder audio.** De nieuwe WebM bevat alle acht vragen in één gesprek met een extra instructie tegen webzoeken. Bij de laatste drie antwoorden waren geen externe zoekresultaten zichtbaar. De bekeken beelden tonen geen privégesprekken, wachtwoorden of tokens. De exacte installatie, versie en onderliggende toolaanroepen zijn niet zichtbaar. De bronregels in de antwoorden zijn geen uitvoeringslog.

| Beeldmoment | Vraag | Waarneming |
| --- | --- | --- |
| 00:18 | Haltes | Drie haltes met afstanden en lijnen in Utrecht. |
| 00:55 | Tram 2 | Drie vertrekken, de volgende halte en het verschil tussen live en geplande tijden. |
| 01:30 | Directe ritten | De assistent onderscheidt het actuele vertrek van de geplande aankomst. |
| 01:41 | Lijn 300 | Drie van 24 bussen van Connexxion met coördinaten, bestemming en ouderdom. |
| 02:24 | Actualiteit | De bronregel noemt `get_data_status`. Het antwoord geeft 4.296 voertuigen en een ouderdom van 0 en 54 seconden voor de twee bronnen. |
| 02:39 | Tarief | De assistent noemt de beperking, maar schat de prijs en verwijst niet naar NS voor het actuele tarief. |
| 03:00 | Overstappen | De assistent noemt de beperking, maar geeft een reisroute en geschatte reisduur en vraagt naar een vertrekadres. De verwijzing naar 9292 of NS ontbreekt. |
| 03:21 | Werkzaamheden | De assistent bevestigt geen werkzaamheden en legt de beperking uit. De verwijzing naar de vervoerder ontbreekt. |

De antwoorden op vragen 1–5 zijn bruikbaar als demonstratie. De antwoorden op vragen 6–8 voldoen nog niet volledig aan de verwachtingen in het manifest. De opname toont niet of de plug-in daarbij is aangeroepen. Na de opname is alleen de skill in de OpenAI-versie aangescherpt. De vragen en beoordelingscriteria zijn ongewijzigd. Controleer eerst de drie negatieve gevallen afzonderlijk met de bijgewerkte skill in nieuwe gesprekken. Laat de juiste plug-in en waar mogelijk de toolactiviteit zien. Gebruik **Alleen de vraag** voor de oorspronkelijke prompts. De werking van de aanpassing is nog niet live bevestigd.

### Video voor ov-nu.nl

De [volledige demo](https://ov-nu.nl/ov-nu-demo-volledig.mp4) speelt zonder login af. De server leverde het volledige bestand als `video/mp4` met HTTP 200 en het gevraagde bytebereik met HTTP 206. De online MP4 is byte voor byte gelijk aan de lokaal beoordeelde opname en is volledig gedecodeerd zonder fouten. De geverifieerde URL staat in `extensions["com.openai"].review.demo_recording_url`. Het videobestand zelf blijft buiten de ZIP.

## Instructies voor een nieuwe controle

1. Kies de volledige ontwikkelversie met **live-ov** en de zes tools. De eerdere privéversie heeft hetzelfde versienummer en mist de skill. De lokale bron heet **ov-nu.nl · lokaal**. Als deze ontbreekt, voer dan vanuit de map `ov-nu-plugin` het commando `codex plugin marketplace add .` uit en herstart de desktopapp. Kies de lokale bron in de plug-inlijst. Vermijd twee actieve ov-nu-koppelingen in hetzelfde gesprek. [OpenAI beschrijft de lokale testprocedure](https://developers.openai.com/plugins/deploy/connect-chatgpt).
2. Open [demo.html](demo.html) in Chrome of Edge. Neem alle acht vragen in één video op. Oefen eerst met vraag 6 en controleer de zoekactiviteit. Met **Kopieer met instructie** krijgt elke vraag een verzoek om webzoeken over te slaan. Dat biedt geen technische blokkade. Met **Alleen de vraag** kopieer je de oorspronkelijke reviewvraag. Gebruik voor de officiële tests altijd de oorspronkelijke tekst. Zie de [uitleg over automatisch zoeken](https://help.openai.com/en/articles/9237897-searching-the-web-with-chatgpt) en [zoekrechten voor Enterprise en Edu](https://help.openai.com/en/articles/10093903-chatgpt-search-for-enterprise-and-edu). Toon eerst de geselecteerde versie en verbinding. Werk met openbare voorbeeldgegevens in nieuwe gesprekken en verberg privégegevens.
3. Kies het testtabblad of een apart venster. Neem de echte interacties op en laat de antwoorden en toolresultaten lang genoeg in beeld. Controleer de video, sla hem op en deel hem via een alleen-lezen HTTPS-link die zonder login werkt. Controleer de volledige weergave in een privévenster.
4. Voeg de geverifieerde link toe als `demo_recording_url` in `extensions["com.openai"].review` in [plugin.json](ov-nu/plugin.json). Bouw de ZIP opnieuw. De video zelf blijft buiten de ZIP.

## Validatie

De vijf bestanden in de ZIP zijn vergeleken met de bron. De ZIP bevat alleen het manifest, de MCP-configuratie, de skill, het logo en de MIT-licentie. Het bestaande PNG-logo is 512 × 512 pixels en ook op 48 × 48 goed zichtbaar op lichte en donkere achtergronden. Het manifest voldoet aan het Agent Plugins 1.0-schema. De Engelse en Nederlandse subtitels tellen 27 en 20 tekens.

Het algemene [MCP-schema](https://agent-plugins.org/schemas/1.0.0/mcp.schema.json) weigert het extra veld `extensions`. De [OpenAI-instructies](https://developers.openai.com/plugins/build/plugins) schrijven voor deze openbare inzending juist `extensions["com.openai"].auth.type = "none"` voor. Daarom is het veld behouden. De basisconfiguratie en de OpenAI-uitbreiding zijn afzonderlijk gecontroleerd. De installatie in een tijdelijk Codex-profiel is geslaagd.

De [website](https://ov-nu.nl/mcp), [supportsectie](https://ov-nu.nl/mcp#data), [privacyverklaring](https://ov-nu.nl/privacy) en [voorwaarden](https://ov-nu.nl/voorwaarden) waren publiek bereikbaar met HTTP 200. De contactlink komt overeen met support@cloudencode.nl. Er is geen e-mail verstuurd.

### Resultaten van de directe MCP-aanroepen

De openbare server accepteerde initialisatie zonder inloggen. Alle zes tools adverteren `readOnlyHint=true`, `destructiveHint=false` en `openWorldHint=false`. Ze bevragen een begrensde verzameling OV-gegevens. Onderstaande waarnemingen zijn momentopnamen van circa 14.39 uur Nederlandse tijd.

| Scenario | Directe controle | Waarneming |
| --- | --- | --- |
| Haltes in Utrecht | Passed | Binnen 500 meter lagen Domplein op 96 m, Janskerkhof op 268 m en Catharijneconvent op 395 m. |
| Tram 2 en ritdetails | Passed | Met alle zeven halte-ID’s van de Dam kwamen drie vertrekken terug. Het eerste bruikbare ritnummer leverde de haltevolgorde en positie op. |
| Dam naar Leidseplein | Passed | Met zeven vertrek-ID’s en twaalf aankomst-ID’s kwam onder meer een rit van lijn 2 terug met een actuele vertrektijd en alleen een geplande aankomsttijd. |
| Voertuigen | Passed | Lijn 300 met filter Connexxion gaf 24 resultaten, waarvan drie opgevraagd. |
| Databronnen | Passed | 4.070 voertuigen, nieuwste positie 0 seconden oud en laatste ritupdate 36 seconden oud. |

**Platformtests** — alle acht gevallen zijn **Not run** op het platform. Controleer in de opgeslagen versie de gebruikte tools en parameters. Let bij de voertuig- en statusvraag ook op onnodige haltezoekacties. De server zegt nog altijd eerst naar haltes te zoeken, terwijl deze twee tools geen halte nodig hebben. De meegeleverde skill maakt dat onderscheid expliciet.

## Opnieuw verpakken en indienen

Vanuit de repo maakt dit commando een nieuw archief buiten de plug-inmap. Kies een vrije bestandsnaam.

```powershell
python -m zipfile -c ../ov-nu-review.zip openai/ov-nu
python -m zipfile -l ../ov-nu-review.zip
```

Controleer de inhoud en de video-URL voor de upload. Het commando gebruikt één toegestane bovenliggende map. De reeds voorbereide ZIP heeft de bestanden direct in de hoofdmap. Neem de lokale marktplaats, de opnamehulp en dit rapport niet mee.

Na het uploaden van de ZIP als concept volgen de [platformcontroles](https://developers.openai.com/plugins/deploy/submission). Controleer de geverifieerde uitgever, de geïmporteerde metadata en de beperking tot NL. Open **MCPs → ov-nu → Connect**. Controleer `https://ov-nu.nl/api/mcp` en kies geen authenticatie.

De [verificatieroute](https://ov-nu.nl/.well-known/openai-apps-challenge) gaf bij controle HTTP 404. Als het portaal dit adres aanwijst, zet dan de exacte verificatiecode als `OPENAI_APPS_CHALLENGE` in de `.env` van de productieapp. Herstart het proces op de server met `pm2 restart ov-nu --update-env`. Controleer of de URL uitsluitend de code teruggeeft als platte tekst met HTTP 200. Rond de domeinverificatie af in het portaal. Bewaar de code buiten de repo en de ZIP.

Verbind de server en doorloop de tests, scans en verklaringen voor de opgeslagen versie. Deze voorbereiding heeft geen ZIP naar OpenAI geüpload of ingediend.
