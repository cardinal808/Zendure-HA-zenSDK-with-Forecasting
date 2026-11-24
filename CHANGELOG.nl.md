# Changelog – Forecasting (NL)

Versies volgen `jaar.maand.volgnummer`; het volgnummer begint elke maand bij 1. Elke versie vermeldt op welke Gielz-versie hij is gebaseerd. [English](CHANGELOG.md)

## Volgende versie (nog niet uitgebracht)

**Betrouwbaarheid per maand: meting begon na elke herstart opnieuw**
- `sensor.forecast_zon_maandmeting` stond op *unknown* zolang er nog geen hele dag gemeten was. Home Assistant herstelt een trigger-sensor met state *unknown* na een herstart **zonder** attributen; daarmee was de tellerstand en de voorspelling van gisteren weg en begon de meting de volgende avond opnieuw. Wie vaker dan om de dag herstart, kreeg nooit een meting (gezien in de exports van 17-11 t/m 24-11). Nu is de state nooit *unknown*: `62%` of *nog geen meting*, met de waarde als getal in attribuut `pct`.

**Diagnose-export en tests** (na de fout in 2026.11.9)
- **Export:** bij de ingevulde Nord Pool-sensor staat nu `raw_voorbeeld`: het aantal regels van `raw_today` en `raw_tomorrow`, de eerste en laatste regel, en of `start` tekst of een datetime is. De lijsten zelf zijn te groot voor de export; zo is toch te zien in welke vorm de integratie ze levert.
- `tools/planner_sim.py` bouwt de lijsten van de Nord Pool-sensor op uit Gielz' sensor in die vorm (datetime bij de HACS-integratie), zodat de simulatie dezelfde invoer krijgt als Home Assistant. `float(none)` en `int(none)` geven nu `none` bij ongeldige invoer, zoals in Home Assistant.
- `tools/scenario_sim.py --regels`: nieuwe regel F, prijzen alleen in de Nord Pool-sensor met datetime-tijden (Gielz' sensor leeg). Met de code van 2026.11.9 faalt deze regel; zo was de fout vóór de release gevonden.

## 2026.11.10 — gebaseerd op Gielz v20261113

**In het kort:** spoedcorrectie voor 2026.11.9. Met de Nord Pool-integratie uit HACS bleef de nieuwe prijzensensor leeg, waardoor de planner *Geen prijzen* toonde en niet laadde. Daarnaast toont de kaart *Optionele pakketten* een verwijderd pakket niet meer als geladen.

**Prijzen (2026.11.9: *Geen prijzen*)**
- `sensor.forecast_prijzen` gaf de lijsten van de Nord Pool-sensor door een `variables:`-stap. De Nord Pool-integratie (HACS) levert `start` en `end` als datetime-object; een lijst daarmee kan Home Assistant niet terugzetten naar een lijst, en kwam als tekst door. De sensor vond dan geen enkel kwartier: `raw_today` leeg, planner *Geen prijzen* (sinds 2026.11.9 betekent dat: niet laden, niet terugleveren, niet vasthouden), en de melding *Geen prijzen sinds …* bleef staan, ook na een herstart. Met Gielz' sensor als bron (tekst) ging het wel goed, en daarom kwam het in de tests niet naar boven.
- Nu gaan alleen aantallen door `variables:` en leest de sensor de lijsten pas in de berekening zelf. Getest met datetime-objecten zoals de integratie ze levert.
- **Vangnet:** is `sensor.forecast_prijzen` leeg terwijl Gielz' `sensor.dynamisch_nordpool` wel prijzen heeft, dan gebruiken planner, prijzenreserve, besparing en EV Gielz' lijsten (zoals vóór 2026.11.9). Of er voor nu een prijs is, toetst de planner daarna nog steeds per kwartier.
- Aanleiding: issue #2 (21-11).

**Optionele pakketten**
- Na het weghalen van een pakket (bv. `zendure_ev.yaml`) bleef het op de kaart *Optionele pakketten* en in de export als geladen staan. Home Assistant houdt de entiteiten van een verwijderd pakket als *Niet beschikbaar* (`restored: true`) in het register. Die tellen nu niet meer mee. Wil je ze helemaal kwijt: Instellingen → Entiteiten, filter op *Niet beschikbaar* en verwijder ze.
- Aanleiding: issue #2 (21-11).

**Nord Pool-sensoren invullen** (geen wijziging): bij Gielz' *Dynamisch Nordpool Sensor* de all-in prijs (met het Nordpool-pakket `sensor.nordpool_kwh_nl_eur_5_09_0`), bij *Marktprijs sensor* de kale marktprijs, met of zonder btw (`…_3_10_0` of `…_3_10_021`; de set leest de btw uit de naam).

## 2026.11.9 — gebaseerd op Gielz v20261113

**In het kort:** correcties na 2026.11.8: *Verbruiksgegevens Resetten* werkt nu ook bij een grote database, de status toont *Accu leeg* in plaats van *Leveren* als de accu op het minimum staat, en de prijzenreserve werkt (geen foutmelding meer in het log). Daarnaast laadt de planner nooit meer zonder prijs voor nu, en leest hij de prijzen rechtstreeks uit de Nord Pool-sensor, zodat hij na middernacht niet meer op Gielz' prijzensensor hoeft te wachten.

**Prijzen na middernacht**
- **Nooit laden zonder prijs voor nu.** Had de planner na middernacht geen prijs voor het lopende kwartier (Nord Pool nog niet doorgeschoven, reserve leeg), dan rekende hij met de prijslijst van gisteren, die helemaal in het verleden lag. De nieuwe planner kon dan gaan laden (gezien bij een gebruiker in de nacht van 20 op 21-11: om 00:00 laden gestart voor €0,35 terwijl 03:45 €0,33 kostte). Nu: geen prijs voor nu in Nord Pool en niet in de reserve = status *Geen prijzen*, niet laden, niet terugleveren en niet vasthouden (gewoon nul op de meter). Attribuut `prijzen_bron` is dan `none`.
- **Prijzen rechtstreeks uit de Nord Pool-sensor.** Nieuwe sensor `sensor.forecast_prijzen` leest `raw_today` en `raw_tomorrow` rechtstreeks uit de sensor in Gielz' veld *Dynamisch Nordpool Sensor* en verdeelt ze op datum. Schuift Nord Pool na 00:00 niet direct door (`raw_today` = gisteren, `raw_tomorrow` = vandaag), dan kloppen de prijzen van vandaag toch. Zonder *15 Minuten Tarieven Actief* gemiddeld per uur, net als Gielz. State = prijs van nu. Geen sensor met `raw_today` (bv. de Nord Pool-integratie van Home Assistant zelf), dan de lijsten van Gielz' `sensor.dynamisch_nordpool`. Planner, prijzenreserve, besparing en EV lezen deze sensor; *Negatieve Prijs* en de besparing zoeken de marktprijs van nu ook in `raw_tomorrow`. Gielz' eigen sensor en grafieken blijven ongewijzigd.
- **Recorder:** `sensor.forecast_prijzen` is uitgesloten (attributen > 16 kB).
- **Vorige actie na een herstart:** de nieuwe planner telt een laadstart niet mee als *Dynamisch laden loopt* aan staat. Na een herstart kan die schakelaar aan staan terwijl de Zendure niet laadt; nu telt hij alleen als de Zendure ook echt laadt (*Vermogen Aansturing* > 100 W).
- **Momentopnames** (Diagnose-export): vier kolommen erbij: `plan_status`, `prijzen_bron`, `actie_nu` (actie van het lopende kwartier) en `dynamisch_laden_loopt`. Zo is een nacht achteraf te volgen met een export van de middag. Oudere regels worden aangevuld met leeg.
- `tools/scenario_sim.py --regels`: nieuwe regel E (verouderde prijslijst na middernacht → *Geen prijzen*, nooit laden). `tools/planner_sim.py` bouwt `sensor.forecast_prijzen` eerst op uit de export.

**Verbruiksgegevens Resetten**
- De automation wachtte 15 seconden na het wissen en laadde dan de statistieken opnieuw. De recorder wist echter op de achtergrond, in delen, achter het gewone schrijfwerk aan; bij een grote database duurt dat minuten. De statistieken laadden de oude 7 dagen opnieuw in en hielden die in het geheugen, zodat *Historie beschikbaar* op 7 van 7 dagen bleef staan (ook na *Herberekenen* en na meerdere keren drukken). Nu wist hij één keer en laadt hij de statistieken elke 30 seconden opnieuw (hooguit 10 minuten), tot geen enkele 7-dagen-statistiek nog meer dan ongeveer een uur historie heeft. Lukt dat niet, dan volgt een melding.
- **Planner negeert oude historie:** reikt de historie verder terug dan de laatste druk op de knop, dan telt de planner hem niet mee (*Historie beschikbaar* 0, met de toelichting dat de recorder nog wist). Zo klopt het plan direct na de reset, ook als de recorder er lang over doet. Nieuw attribuut `historie_wacht_op_reset`.
- Een 7-dagen-sensor die direct na de reset nog geen waarde heeft, telde met de vorige waarde (bedoeld voor een herstart). Direct na een reset tellen lege sensoren nu als 0 (nieuw attribuut `historie_reset` van het plan onthoudt de laatste druk op de knop).
- **Eerste druk telt:** de allereerste druk op de knop (van *onbekend* naar een tijd) werd genegeerd, door de automation én door het verbruiksprofiel.
- Aanleiding: melding van een gebruiker met een grote database (21-11).

**Status *Accu leeg***
- Met de nieuwe planner stond de status op *Leveren* (uitleg *Accu levert nu aan het huis*) terwijl de accu op het minimale laadpercentage stond en dus niets leverde. Kan de accu dit kwartier niet leveren (ook niet met zon), of houdt hij een lege accu vast, dan is de status nu *Accu leeg*, met de uitleg *Accu is leeg (minimale laadpercentage): het huis gebruikt nu het net.* Dezelfde naam als in de balk *Plan* van de Plan Tijdlijn. De aansturing verandert niet (de automation laadt nog steeds alleen bij *Laden*). Nieuw attribuut `optimaal.leeg_nu`.

**Prijzenreserve: foutmelding `'this' is undefined`**
- De prijzenreserve (`sensor.forecast_prijzen_reserve`, sinds 2026.11.8) las zijn eigen vorige prijzen met `this` in het `variables:`-blok van de trigger-sensor. Daar bestaat `this` niet (alleen in `state:` en `attributes:`), dus elke trigger (start, wijziging van de Nord Pool-sensor, elke 5 minuten) gaf in het log *Error doing job: Task exception was never retrieved … UndefinedError: 'this' is undefined* en werd afgebroken. Daardoor werd de reserve nooit bijgewerkt: bij uitval van Nord Pool na middernacht had de planner geen bewaarde prijzen. Nu via `state_attr('sensor.forecast_prijzen_reserve', 'raw')`.
- Aanleiding: melding van een gebruiker (21-11).

## 2026.11.8 — gebaseerd op Gielz v20261113

**In het kort:** een nieuwe planner (standaard aan) die per kwartier de goedkoopste keuze maakt over vandaag en morgen, met de oude planner nog één versie als terugval; optioneel terugleveren uit de accu; een overzichtelijker plankaart en Plan Tijdlijn; een sneller dashboard; een vereist Recorder-pakket; een optioneel Quooker-pakket; prijzenreserve bij uitval van Nord Pool.

**Nieuwe planner (standaard aan)**
- Eén berekening in plaats van losse regels (pad-check, rendementsfilter, minimale spread, slim vasthouden, vasthouden tussen laadslots, dal-blokkade, vooraf ontladen, scenario A/B). Met dynamisch programmeren over de laadstand (40 stappen) kiest hij per kwartier tot het einde van de bekende prijzen de goedkoopste actie: **laden** uit het net, **vasthouden**, **leveren** aan het huis of (optioneel) **terugleveren**. Vóór ±13:00 rekent hij voor morgen met het patroon van vandaag. Status, regel *Plan*, blok *Planning*, Plan Tijdlijn en aansturing komen uit hetzelfde plan.
- **Standaard aan:** de schakelaar *Nieuwe planner (uit = oude planner)* (`input_boolean.forecast_nieuwe_planner`) gaat na de upgrade één keer vanzelf aan (automatisering `forecast_nieuwe_planner_standaard`, vlag `input_boolean.forecast_nieuwe_planner_ingesteld`). Uitzetten = terugval naar de oude planner; die blijft nog één versie bestaan. De nieuwe planner zet het gedeelde accumodel vanzelf aan (één verloop van de accu voor plan, tijdlijn en *accu leeg*).
- **Status:** *Laden*, *Vasthouden*, *Leveren* of *Terugleveren* (de automation laadt alleen bij *Laden*). Attribuut `planner` (`nieuw` / `huidig`), plan in `optimaal` (o.a. `laden`, `leveren`, `vasthouden`, `terugleveren`, `kosten`), actie per kwartier in de grafiekdata (`optimaal_acties`).
- **Afwegingen:** elke laadstart kost €0,02 (`c_opt_laadstart`) en elke vasthoudstart €0,005 (`c_opt_vasthoudstart`), zodat hij aaneengesloten laadt en niet voor een paar tienden van een cent vasthoudt (vasthouden betekent na de standby-vertraging een flash-schrijfactie). De vorige actie telt mee, ook vanuit de huidige toestand (laden loopt / vasthouden actief). De laadmarge telt als zoveel procent meer verbruik. Wat aan het eind in de accu zit, telt mee tegen de goedkoopste prijs × ontlaadrendement. De actie van nu wordt gekozen vanaf de echte laadstand (niet afgerond op 40 stappen).
- **Kalibratie zit in de berekening:** haalt de accu binnen de horizon geen 100%, dan kost dat vanaf de halve drempel van *Kalibratie na dagen* oplopend tot €0,30 (`c_opt_kal_zacht`) en op de drempel €2 (`c_opt_kal_hard`). Hij kiest zelf de goedkoopste manier, ook met zon. Het blok *Planning* toont *Kalibratie: accu op 100% om …*.
- **Terugleveren (optioneel):** schakelaar *Nieuwe planner mag terugleveren* (`input_boolean.forecast_nieuwe_planner_terugleveren`, standaard uit). Per kwartier weegt hij ook terugleveren af (accu op vol ontlaadvermogen: eerst het huis, de rest naar het net), bijvoorbeeld 's ochtends ruimte maken voor de zon of opgeslagen zon 's avonds terugleveren. Rekent met de terugleverprijs **zonder saldering** (kale marktprijs + opslag + zonnebonus), ook in 2026. Alleen met een echte marktprijs (*Marktprijs sensor*) en met *PV Export Uitgeschakeld* uit. De automation gebruikt de bestaande tak *terugleveren* (reden *nieuwe planner*).
- **Negatieve prijzen en zonoverschot:** de nieuwe planner maakt zelf ruimte vóór een negatief venster en houdt alleen vast als dat goedkoper is; zon-overschot dat niet in de accu past telt mee tegen de terugleverprijs. Vooraf ontladen gaat met de nieuwe planner niet meer voor op vasthouden. *Niet terugleveren bij negatieve prijs* werkt zoals altijd.
- **Getest:** gesloten lus per kwartier (`tools/scenario_sim.py --opt`) binnen €0,004 van het optimum in alle scenario's; testmatrix met uurprijzen, Forecast.Solar, zonder zonvoorspelling, accu's van 2,88 tot 23 kWh, max. 90% + kalibratie, zonder marktprijs, lege/volle accu, marges, uitval van Nord Pool en middernacht (NL = EN). Terugrekenen 3-2 t/m 18-11 met kwartierprijzen van 2026 en de zon van een SolarEdge-installatie (`tools/terugrekenen.py`, regels 2027): zonder accu €486, nieuwe planner €153, met terugleveren €72. Niet weten wat de prijzen van morgen zijn kostte minder dan een euro.
- Aanleiding: exports 18-11. De oude planner hield een volle accu de hele dag vast (*bijladen kost €0,394*), ook in de avondpiek, en plande laden in een volle accu. De nieuwe planner levert in de piek, laadt niet en bewaart lading voor de duurdere uren van morgen.
- Attributen `accumodel` (`klassiek` / `gedeeld`) en `rekentijd_s` (rekentijd van de planner), ook in `meta` van de diagnose-export.
- Wiki: nieuwe pagina *Nieuwe planner*.

**Plankaart en Plan Tijdlijn**
- **Blok *Planning*** (met de nieuwe planner aan; zonder uitlegzin): *Nu*, *Laden* (met kWh en gemiddelde prijs), *Leveren* (met kWh; alleen kwartieren waarin de accu echt levert, blokjes onder 0,1 kWh vallen weg), *Vasthouden*, *Terugleveren* (alleen als gepland), kalibratie, laadstand om middernacht, *leeg (morgen) om …* en de kosten tot het einde van de bekende prijzen. Zolang de prijzen van morgen onbekend zijn, tonen *Leveren* en *Vasthouden* alleen vandaag, en heet een laadblok van morgen *indicatief* (ook in de uitleg, en het telt dan niet mee in het totaal).
- Bij *Morgen*: *Planning morgen: laden …; leveren …; vasthouden …; terugleveren …*. De regels van de oude planner (*Scenario*, *Plan van vandaag loopt tot*, *Accu houdt nu vast*, *Uit het net laden*, de indicatie van morgen, *Negatieve prijzen*, *Terugleveren vóór de zon*) verdwijnen met de nieuwe planner aan. Staat de schakelaar uit, dan rekent de nieuwe planner mee in het blok *Nieuwe planner (rekent mee)*, met de kosten naast die van het huidige plan.
- **Plan Tijdlijn:**
  - nieuwe balk *Plan* onder de prijzen: per kwartier laden (blauw), leveren (oranje), vasthouden (grijs), terugleveren (rood), zon (geel: de zon dekt het verbruik of laadt de accu) of accu leeg (donkergrijs);
  - *Accu* en *Net* samengevoegd tot één grafiek *Net en accu kW … en laadpercentage*, als vlakken in traptreden: boven de nul uit het net (paars huis, blauw accu laden) en zon naar de accu (geel), onder de nul uit de accu (oranje leveren, rood terugleveren) en zon naar het net (grijs); laden uit het net telt één keer;
  - muis-over toont altijd het kwartier (of uur) onder de muis (de grafiekbibliotheek koos bij kolommen vaak het buurslot; bij uurprijzen stond er 21:30 bij het uur 21:00–22:00);
  - bij uurprijzen sluiten de kolommen aan (het laatste slot was te smal, waardoor alle kolommen smaller werden);
  - nieuwe reeks `leveren` in de tijdlijn; met de oude planner afgeleid uit het ontladen.
- **EN-dashboard:** de balk *Plan* las in een tussenversie de NL-sensor; nu `sensor.zendure_forecast_chart`.

**Configuratie opgeschoond**
- Schakelaars heten *Nieuwe planner (uit = oude planner)* en *Nieuwe planner mag terugleveren*.
- *Gedeeld accumodel* staat niet meer op het dashboard (de nieuwe planner zet het zelf aan).
- *Niet ontladen in goedkoop dal*, *Slim vasthouden* en *Accu ontladen bij negatieve prijzen* / *bij zonoverschot* (blok Negatieve Prijs) zijn alleen zichtbaar als *Nieuwe planner* uit staat, met *(oude planner)* in de naam: met de nieuwe planner aan doen ze niets.

**Dashboard sneller**
- *Dynamisch Vandaag* en *Morgen* tekenen eens per minuut opnieuw in plaats van elke seconde.
- *Batterij (10 minuten)* haalt elke 15 seconden nieuwe gegevens op in plaats van elke 5.
- De grafieken over 2 en 24 maanden (Nul Import, Import | Export, Gezondheid) bewaren hun gegevens in de browser (`cache: true`).
- Plan Tijdlijn: de balk is één reeks met een kleur per kwartier en de onderste grafiek tekent vlakken; ongeveer 2,5 keer minder elementen.
- Verbruiksprofiel: de grafiek per uur is weg (de grafiek per kwartier laat hetzelfde fijner zien).

**Nieuw vereist pakket: Recorder (`zendure_recorder.yaml`)**
- Slaat vaak bijwerkende entiteiten van de set niet op in de recorder: de Gielz-automatisering, vermogens en indicaties zonder grafiek, de grafiekdata (> 16 kB), Gielz' prijssensoren `sensor.dynamisch_nordpool` en `sensor.dynamisch_goedkoopste_periode` (> 16 kB; Home Assistant waarschuwde elk kwartier, de prijsgrafieken lezen ze live), hulpsensoren (prijzen reserve, sensorkandidaten, meldingen), de bronnen van de kWh-tellers en de logs van het Export-pakket. De sensoren werken gewoon door; alleen hun geschiedenis vervalt.
- Bewust niet uitgesloten: wat in een grafiek staat (*Zendure 2400 AC Vermogen Aansturing*, de drie PV-vermogens) en de bronnen van gemiddelden, tellers en statistieken.
- Werkt naast een eigen `recorder:` in configuration.yaml (Home Assistant voegt de lijsten samen); zet in het pakket geen losse sleutels zoals `purge_keep_days`.

**Nieuw optioneel pakket: Quooker (`zendure_quooker.yaml`)**
- Korte, hoge pieken van bv. een Quooker (naverwarmen, ook 's nachts om de paar uur ~2,2 kW), waterkoker of inductieplaat komen uit het net in plaats van uit de accu. Zonder dit pakket volgt de accu in de NOM-modussen elke piek: op- en afschakelen, vaak omschakelen van het relais en na de piek kort terugleveren door de regelvertraging.
- Vul bij **Vermogenssensoren** één of meer sensoren in, gescheiden door komma's (W, kW of A; A × 230 V). Boven de **drempel** (standaard 1000 W) is `sensor.zendure_quooker_ontlaad_correctie` het opgetelde vermogen; de NOM-ontlaadblokken trekken dat af van de P1-meter, net als bij de auto en de airco. Bij laden uit zon verandert er niets: de piek gaat dan van het laadvermogen af.
- Automation (NL en EN): de 6 berekeningen met de EV- en HVAC-correctie trekken ook `sensor.zendure_quooker_ontlaad_correctie` / `sensor.zendure_quooker_discharge_correction` af. Zonder het pakket is die 0.
- Dashboard: blok **Forecasting Configuratie (Quooker)**, alleen zichtbaar als het pakket geladen is, en een regel in de kaart Optionele pakketten.
- **Apart tellen:** het verbruik boven de drempel telt niet mee in het verbruiksprofiel, het dagverbruik en het zelfverbruik van de planner, net als bij de auto en de airco (de accu levert het niet, dus de planner hoeft er niet voor te laden). Tellers `sensor.zendure_quooker_apart_totaal`, `..._apart_uit_zon_totaal` en de 7-daagse cijfers; regel *Apart geteld (7 dagen)* in het blok. *Verbruiksgegevens resetten* wist ook deze tellers.
- Dashboard: sectie *Status* in het Quooker-blok (vermogen, afgetrokken van P1, apart geteld, waarvan uit zon) en grafiek *Quooker en accu (afgelopen 6 uur)* met Quooker, correctie, Zendure en P1.
- Diagnose-export: kolom `quooker_correctie_w` in de momentopnames (oudere regels krijgen daar een lege waarde), `sensor.zendure_quooker_vermogen` en de apart-tellers bij details.

**Oude planner (terugval): laden begrensd door de ruimte op het moment zelf, niet die van nu**
- De toewijzing van laadslots aan dure kwartieren begrensde het totaal op de ruimte die de accu *nu* heeft. Laden in de middag voor de avondpiek en 's nachts voor de ochtendpiek deelden dan die ruimte, en de nacht at hem op (aanleiding: Omnibattery 2.0, discussie #865). Nu rekent de planner het verloop van de accu per prijsslot door (verbruik eruit, zon erin) en mag een laadslot alleen vullen tot de ruimte tot aan het dure kwartier dat het bedient. Nieuwe variabelen `pad_slots` en `pad_basis`.
- **Slim vasthouden kijkt tot het eerstvolgende geplande laden** (`vh_eind_ts`): de lading van nu gaat naar de duurste kwartieren vóór dat laden. Eerder zette elk gepland laden vóór het einde van het gat (ook de nacht ná de avondpiek) slim vasthouden helemaal uit.
- **Vasthouden tussen laadslots staat los van *Slim vasthouden*:** wat de accu nu levert en later met verlies wordt bijgeladen, kost altijd meer dan nu inkopen; de schakelaar zette dat ook uit. Met de schakelaar uit leverde de accu overdag en laadde hij daarna steeds opnieuw bij (aanleiding: Omnibattery 2.0).
- **Bij gelijke prijs het laatste kwartier vóór de piek:** de toewijzing koos bij precies gelijke prijzen het vroegste kwartier; dan stond de accu uren vol en werd hij steeds een beetje bijgeladen.
- Gesloten lus (`tools/scenario_sim.py`), netto kosten oud → nieuw (optimum): middag + nacht bij 60% €5,94 → €5,74 (€5,74), bij 20% €6,71 → €6,49 (€6,49), bij 95% €5,11 → €5,08 (€5,08); drie tarieven met slim vasthouden ongewijzigd op het optimum.

**Prijzen na middernacht: reserve uit de prijzen van gisteren**
- Valt Nord Pool na middernacht uit (de HACS-sensor geeft dan soms uren geen `raw_today`, of nog die van gisteren), dan plande de planner niets meer en werd er niet geladen. Nieuwe sensor **Forecast Prijzen Reserve** (`sensor.forecast_prijzen_reserve`) bewaart elke 5 minuten de prijzen van morgen zodra ze bekend zijn; heeft Nord Pool geen prijs voor nu, dan rekent de planner met die reserve (attribuut `prijzen_bron`: `nordpool`, `reserve` of `none`). Prijzen van morgen die later binnenkomen worden achter de reserve geplakt.
- Melding in de plankaart als Nord Pool langer dan 5 minuten geen prijs voor nu geeft: waarschuwing als de reserve het overneemt, fout als ook de reserve leeg is (aanleiding: diagnose-export QempZoR).

**Besparing opnieuw beginnen**
- De knop heet nu **Besparing Opnieuw Beginnen** (dashboard: *Opnieuw beginnen (alle periodes)*) en zet naast het totaal ook vandaag, deze maand, dit jaar en gisteren op nul. Installaties van vóór 2026.11.7 met een verkeerde vaste-tariefinstelling hadden een negatieve dynamische kostenpost; alleen het totaal resetten liet maand en jaar fout.
- Melding in de plankaart als de dynamische kosten van deze maand of het totaal negatief zijn terwijl er wel stroom uit het net is gehaald.
- Let op: in de statistiekgrafieken per bron geeft de reset een negatieve sprong op de dag zelf.

**Melding bij een zeer lage betrouwbaarheid zonvoorspelling**
- Staat de algemene of een maandwaarde tussen 0 en 10%, dan meldt de plankaart dat de planner met dat percentage van de verwachte zon rekent. Meestal is een factor (1 = 100%) ingevuld.

**Planner: minder laadstarts en tijdlijn met vasthouden (oude planner), bijsturen op het verbruik (beide)**
- **Minder laadstarts:** de toewijzing koos per kwartier het goedkoopste, ook als dat een los gaatje van één kwartier tussen twee laadblokken gaf (vaak een honderdste cent verschil; aanleiding: QempZoR, 01:30–01:45 en 02:00–05:45). Nu ruilt de planner een kwartier aan de rand van een blok (of een los kwartier) tegen een kwartier dat het gat dicht of aansluit, als dat hooguit €0,005/kWh duurder is (`c_gat_max_verschil`) en er tussen de twee geen duurder kwartier ligt. Geldt voor het plan van vandaag en de indicatie van morgen; aantal kwartieren en kWh blijven gelijk, het lopende kwartier blijft staan.
- **Regel *Plan* na middernacht:** valt al het laden na middernacht en is er een indicatie voor morgen, dan toont de regel *Plan* de voorlopige planning (die om 00:00 het plan vervangt), niet meer het laden van het plan van vandaag. Onder *Vandaag* staat dan *Uit het net laden: vandaag niets meer*, vervalt de regel *Planning* en telt *Verwacht verbruik* dat laden niet mee (die gingen over het plan dat om 00:00 vervangen wordt). *Accu houdt nu vast* alleen nog als er iets in de accu zit.
- **Plan Tijdlijn houdt vast zoals de automation:** in goedkope dalen, tussen laadslots (later laadslot na verlies duurder), bij slim vasthouden vandaag onder de grensprijs en morgen onder een eigen grensprijs (`tl_grens_morgen`: de verwachte lading van morgen dekt precies de duurste kwartieren). Eerder ontlaadde de tijdlijn in de goedkopere middaguren en was hij vóór de avondpiek leeg, terwijl de accu in werkelijkheid vasthoudt (aanleiding: QempZoR). Nieuwe reeks `vasthouden` in de tijdlijn.
- **Bijsturen als het verbruik afwijkt:** het verbruiksprofiel bewaart de laatste 6 gemeten uren met wat het profiel ervoor verwachtte (attribuut `recente_uren`). Wijkt het verbruik af, dan rekent de planner de komende 6 uur met een factor (gemeten ÷ verwacht, begrensd op 0,7–1,5, gedempt naar het aantal uren, aflopend naar 1). Attribuut `verbruik_bijsturing`; regel op de plankaart bij minstens 5% afwijking.

**Planner rekent niet meer bij elke procent**
- De planner herberekent elk kwartier en bij wijzigingen in instellingen of prijzen, niet meer bij elke procent laadpercentage (dat was 10–35 keer per uur). Een extra trigger zodra de accu op 1% onder het max. laadpercentage zit, zodat het laden op tijd stopt. Nord Pool alleen bij nieuwe prijzen (`raw_today` / `raw_tomorrow`), niet meer bij de prijswissel per kwartier (die viel samen met het kwartierritme); het gemeten laadvermogen (alleen informatief) is geen trigger meer. Samen: 4 keer per uur, plus bij nieuwe prijzen en wijzigingen in instellingen.

**Automatiseringen indelen**
- Knop **Automatiseringen indelen** in het blok Diagnose-export: zet alle automatiseringen van de set (ook Gielz' *Zendure zenSDK (Gielz)*) in de categorie **Zendure zenSDK Forecasting**. Een categorie kan niet in YAML; de knop gebruikt de websocket van HA (beheerder, button-card). Een eigen categorie blijft staan.

**Tools**
- `tools/scenario_sim.py` `--model`: met de schakelaar Gedeeld accumodel aan.
- `tools/scenario_sim.py`: gesloten-lus-simulatie per kwartier op synthetische scenario's, vergeleken met het optimum (dynamisch programmeren), en `--regels`: regeltests over 54 situaties (meer verbruik → nooit minder laden, geen verliesgevend slot, plan stabiel na een kwartier).

**Upgraden**
- Vervang **alle** bestanden (ook de optionele pakketten die je gebruikt en de automation), zet het nieuwe vereiste pakket `zendure_recorder.yaml` erbij, **herstart** Home Assistant (nieuwe helpers; recorder-instellingen worden alleen bij een herstart ingelezen) en plak het dashboard opnieuw via de Raw configuratie-editor.
- **De planner werkt anders:** na de herstart staat *Nieuwe planner* aan (eenmalig). De status is dan *Laden*, *Vasthouden*, *Leveren* of *Terugleveren*, en de plankaart toont het blok *Planning*. Terug naar de oude planner: zet *Nieuwe planner* uit (Configuratie → Forecasting Configuratie (Basis)); dan verschijnen ook de schakelaars van de oude planner weer.
- Terugleveren uit de accu: zet *Nieuwe planner mag terugleveren* aan (vereist de *Marktprijs sensor* en *PV Export Uitgeschakeld* uit).
- **Eigen recorder-uitsluitingen nakijken:** staan `sensor.zendure_2400_ac_vermogen_aansturing` of de PV-vermogens (`..._vermogen_pv_totaal`, `..._pv_naar_huis`, `..._pv_naar_batterij`) bij jou onder `recorder: exclude` in configuration.yaml, haal ze daar weg: anders blijven de batterij- en PV-grafiek op *Loading* staan (Ontwikkelhulpmiddelen → Statistieken meldt dan *wordt niet langer geregistreerd*; niet de statistieken verwijderen). Een eigen uitsluiting van `sensor.zendure_forecast_grafiek` mag blijven staan of weg.
- Problemen of vreemde keuzes: maak een diagnose-export (het plan van de nieuwe planner zit erin als `optimaal` / `optimaal_acties`) en zet zo nodig *Nieuwe planner* uit.

## 2026.11.7 — gebaseerd op Gielz v20261113

**Helios Forecast als zonvoorspelling, met detail per kwartier**
- [Helios Forecast](https://github.com/ReikanYsora/Helios-Forecast) werkt nu net zo goed als Solcast. Vul bij **Zon resterend vandaag** `sensor.<naam>_energy_today_remaining` in en bij **Zon morgen** `sensor.<naam>_energy_day_2` (day 1 is vandaag, day 2 is morgen).
- De planner haalt de curve per kwartier uit het attribuut `forecast` van de *Power now*-sensor van hetzelfde Helios-apparaat (`sensor.<naam>_power_now`, ook als die hernoemd is) en zet die om naar halve uren, zoals Solcast. Daardoor weten de pad-check (*zon dekt vanaf*), vooraf ontladen, ontladen bij zonoverschot en de Plan Tijdlijn ook met Helios hoe laat de zon het verbruik dekt. Eerst viel de planner terug op *zonsopkomst + 3 uur*.
- Sensor-herkenning: Helios Forecast wordt gevonden na Solcast en vóór Forecast.Solar.
- Tip: Helios corrigeert zichzelf met je gemeten opbrengst. Laat **Betrouwbaarheid zonvoorspelling** daarom op 100%, anders corrigeer je dubbel.

**Fix: nachtladen stopte elke 2 minuten (alleen de EN-set)**
- De laadcontrole (sinds 2026.11.5) keek in de Engelse automation naar de planner-status `Charging`, maar de Engelse planner zegt `Charge`. Daardoor stopte hij elke lading na een minuut en startte de laadtak hem twee minuten later opnieuw. Elke herstart liet een wachtende run achter, tot de automation zijn maximum aan parallelle runs bereikte (*Maximum number of runs exceeded*) en aan het eind van het slot alle wachtende runs tegelijk een stop naar de Zendure stuurden (*Client error … /properties/write*). De Nederlandse set had hier geen last van.
- Daarnaast stopt een laad-run nu vanzelf als het laden elders al gestopt is (bv. door de laadcontrole), zodat runs zich niet meer kunnen opstapelen (EN en NL).

**Fix: besparing rekende bij een nieuwe installatie met een opslag levering van −1 €/kWh**
- Home Assistant start een `input_number` zonder opgeslagen waarde op zijn minimum. **Dynamische opslag levering** en **Vast contract tarief teruglevering** begonnen daardoor op −1 €/kWh. Met het Nordpool-pakket is het opslagveld op het dashboard verborgen, dus het viel niet op, maar de besparing telde het wel mee: elke kWh werd ongeveer €1 goedkoper en *Besparing* en de terugverdientijd kwamen veel te hoog uit (gezien in een export: €86 in 8 dagen).
- Met het Nordpool-pakket telt de opslag levering nu helemaal niet meer mee (de all-in prijs bevat hem al).
- Nieuwe automatisering *Besparing Standaardwaarden*: zet beide velden bij de start op 0 als ze op −1 staan (logboekregel). Al opgebouwde besparing blijft zoals hij was.

**Terugleverprijs: saldering tot en met 2026, daarna zonder btw (schakelt vanzelf om op 1 januari 2027)**
- **Saldering t/m 31-12-2026, daarna zonder** (geen keuze): elk kwartier dat vóór 1 januari 2027 00:00 begint telt met saldering, daarna zonder.
- Zolang saldering geldt: terugleverprijs = marktprijs **met** btw + energiebelasting (incl. btw) + bonus + opslag. Via saldering krijg je de energiebelasting terug; die telde eerst niet mee. Gevolg: *niet terugleveren bij negatieve prijs* grijpt nu pas in als de marktprijs onder ongeveer −€ 0,11 zakt (eerst al onder € 0, terwijl terugleveren dan nog geld opleverde), en de besparing waardeert teruglevering hoger.
- Vanaf 1 januari 2027 (per kwartier, dus ook vooraf ontladen voor kwartieren ná middernacht): marktprijs **zonder** btw (particulieren betalen en krijgen geen btw over teruglevering) + bonus + opslag, zonder energiebelasting.
- Of de marktprijs-sensor btw bevat, haalt de set uit de naam van de Nord Pool-sensor: `sensor.nordpool_kwh_nl_eur_5_10_021` = incl. 21% btw, `..._0` = zonder btw. Een andere sensor wordt als incl. btw gezien. Het dashboard toont dit bij **Marktprijs sensor is** (geen instelling).
- Energiebelasting en btw-% komen uit het Nordpool-pakket. Zonder dat pakket: nieuw veld **Energiebelasting bij saldering (incl. btw)** (`input_number.teruglevering_energiebelasting`).
- `sensor.zendure_terugleverprijs_nu` heeft nieuwe attributen `saldering_actief`, `saldering_tot`, `saldering_tot_ts`, `btw_pct`, `markt_btw_factor`, `eb_saldering`; de besparing en de planner (vooraf ontladen) rekenen daarmee per kwartier.
- **Besparing, vast contract:** zolang saldering geldt telt teruglevering tegen het leveringstarief. Het veld heet nu **Vast contract tarief teruglevering (zonder saldering)**: vul de terugleververgoeding van je contract voor 2027 in.

**Dynamisch en Forecasting altijd op het dashboard**
- De schakelaars *Dynamisch Tonen Op Dashboard* en *Forecasting Tonen Op Dashboard* zijn weg; de dynamische informatie en de Forecasting-sectie (en -instellingen) staan altijd op het dashboard. `input_boolean.forecast_tonen_op_dashboard` is verwijderd; Gielz' `input_boolean.dynamisch_tonen_op_dashboard` blijft in zijn pakket bestaan maar wordt niet meer gebruikt. *Help* blijft.

**PV-informatie vanzelf bij een Zendure met zon-ingangen**
- De schakelaar *PV Tonen Op Dashboard* is weg. De PV-grafiek en -badges (tab Zendure), *Gielz Configuratie (PV)* en *PV Export Modus* (tab Gezondheid) staan nu op het dashboard als de Zendure zon-ingangen heeft (Pro, Plus of Hyper, `binary_sensor.zendure_heeft_pv_ingangen`; onbekend = zichtbaar). Bij een 2400 AC of AC+ verdwijnen ze vanzelf.
- Gielz' `input_boolean.pv_tonen_op_dashboard` blijft in zijn pakket bestaan maar wordt niet meer gebruikt.

**Fix: controle van alle bestanden (15-11)**
- EN-dashboard: Gielz' grafiek *Import | Export* was beschadigd bij het toevoegen van het verbruiksprofiel (de Export-reeks miste statistiek, kolom en kleur; de tellerkaart stond onderaan). Hersteld zoals bij Gielz.
- Dashboard: in drie helpteksten van Gielz waren de harde regeleinden (twee spaties) weggevallen, waardoor regels aan elkaar liepen. Hersteld.
- Plan-kaart en *Verzamelde gegevens*: geen templatefout meer als de planner nog niet bestaat (dashboard geplakt vóór de herstart); het plan toont dan een melding.
- Gecontroleerd: alle verwijzingen naar entiteiten en attributen tussen de bestanden, NL = EN, en de Gielz-bestanden wijken alleen af op de bedoelde plekken (modus *Dynamisch NOM + Forecasting*, `pv_active` zonder pvStatus, EV/HVAC-correctie en dal-blokkade in NOM, controles niet in Forecasting-modus).

**Dashboard rekent niet meer zelf (16-11)**
- **Verbruik per weekdag** berekent de planner (attributen `verbruik_per_weekdag_kwh` en `profiel_weken_per_weekdag`), met dezelfde menging als het plan. De kaart *Verzamelde gegevens* en de grafiek *Verbruik per dag* lezen dat alleen nog (rekenden eerst elk zelf, en zonder de terugval op het daggemiddelde die het plan gebruikt).
- **Plan-kaart:** wat het huis direct uit het net koopt (`direct_net_kwh`), het deel van de energiebalans dat niet wordt opgeslagen (`netladen_niet_opgeslagen_kwh`) en de gemiddelde terugleverprijs bij *Negatieve prijzen* (`vooraf_terugleverprijs`) en *Terugleveren vóór de zon* (`zonoverschot_terugleverprijs`) komen uit de planner.
- **Nieuwe sensor `sensor.forecast_meldingen`** (aantal; attribuut `meldingen` met id, niveau en tekst): ontbrekende HACS-kaarten, nieuwe release, modus niet actief, zon-forecast niet beschikbaar, ingevuld veld zonder bestaande sensor. De plan-kaart toont deze lijst; de diagnose-export neemt hem op (`meta.meldingen`). Alleen het verschil tussen dashboard- en pakketversie controleert de kaart zelf.
- **Besparing:** de tabel *Overzicht* leest de sensoren per periode (Vandaag, Deze Maand, Dit Jaar, totaal) in plaats van zelf uit de emmers te rekenen; nieuw attribuut `kosten_vast_zonder_zon_en_accu`.
- **Kaart Optionele pakketten** gebruikt het attribuut `pakketten` van `sensor.forecasting_versie`.

**Kalibratieladen standaard na 21 dagen** (was 14). Geldt voor nieuwe installaties en als het veld op 0 staat; een eerder ingestelde waarde blijft staan.

**Kalibratieladen: vroeg doorladen naar 100% (17-11)** — vanaf de halve drempel: komt de accu met het geplande netladen toch op minstens 85% (of laadt hij al en zit hij daar), dan laadt hij door tot 100% in de goedkoopste kwartieren rond dat laadblok. Kost weinig extra en de teller begint eerder opnieuw. Plan-regel *Kalibratie*: "… komt toch op ongeveer X%: hij laadt door tot 100%". Attribuut `kalibratie_vroeg_soc`.

**Fix: vasthouden tussen laadslots alleen bij echt bijladen (16-11)**
- Een volle accu (98%) bleef 's ochtends in een duur kwartier (€0,407) in stand-by, omdat er om 13:15 een restje van 0,24 kWh bijladen gepland stond (€0,357 / 84,5% rendement = €0,423). Wat de accu nu levert, wordt dan niet bijgeladen maar gewoon eerder gebruikt; het plan zelf rekende ook al met ontladen.
- Vasthouden tussen laadslots geldt nu pas bij minstens 0,5 kWh gepland netladen later (dezelfde grens als slim vasthouden), en de prijs nu moet minstens €0,01 onder de laadprijs na verlies liggen.

**Nieuw: laden bij een negatieve inkoopprijs (16-11)**
- Is de all-in leveringsprijs negatief (je krijgt betaald om af te nemen), dan laadt de accu in al die kwartieren tot vol, met vol vermogen. Buiten rendementsfilter en minimale spread; de zon van later telt niet mee. Alleen in de modus *Dynamisch NOM + Forecasting*.
- Regel **Negatieve inkoopprijs** in het plan; attributen `negatief_inkoop_laden`, `_kwartieren`, `_van`, `_tot`, `_prijs`.

**Beslissingslog: de echte reden bij *Ontladen gestopt* (16-11)**
- Was altijd *goedkoop dal of HVAC aan*, ook bij slim vasthouden. Nu bv. *slim vasthouden, accu bewaard voor prijzen vanaf €0,405 (nu €0,397)*, *vasthouden tot het volgende laadslot, bijladen kost na verlies €0,423*, *goedkoop dal (onder €0,316)* of *airco aan*. Nieuw plan-attribuut `tussen_laden_grensprijs`.

**Fix: prijs kort na een herstart (16-11)**
- Na een herstart rekende de Nord Pool-sensor van het Nordpool-pakket soms even zonder energiebelasting, opslag en btw (de invoervelden waren nog niet geladen): in de export van 16-11 o.a. €0,137 om 14:15 terwijl het €0,28 had moeten zijn. Het pakket gebruikt dan de standaardwaarden (btw 21%, energiebelasting €0,09161, opslag €0,02).
- **Besparing:** een all-in prijs onder de kale marktprijs (kan niet) wordt niet meer bewaard; dat kwartier wordt afgerekend met de prijs van de volgende meting.

**HVAC: aanpak per airco-modus (16-11)**
- Onder *Aanpak per modus* kies je per modus *Standaard*, *Niet ontladen* of *Airco niet uit accu* (bv. Koelen: Airco niet uit accu, Verwarmen: Niet ontladen). *Standaard* = de algemene aanpak. Nieuwe `input_select.hvac_aanpak_verwarmen` / `_koelen` / `_drogen` / `_ventileren` / `_auto` en `sensor.hvac_aanpak_nu` (de aanpak die nu geldt).

**Besparing per bron als losse sensoren (16-11)**
- `sensor.zendure_besparing_zonnepanelen`, `_dynamische_tarief` en `_accu_en_slim_laden` (totaal, zelfde getallen als de attributen van `sensor.zendure_besparing`). Nieuwe gestapelde grafiek **Besparing per bron per dag** op tab Besparing; telt vanaf deze update.

**Plan Tijdlijn en verbruiksprofiel (16-11)**
- **Plan Tijdlijn:** terugleveren uit de accu (bij zonoverschot of vóór negatieve prijzen) staat in de accu-rij in rood, en het net toont de teruglevering; gepland laden van de auto (EV-pakket, *Nacht*) staat als paarse lijn bij Zon en verbruik en telt mee in het net. EV-pakket: nieuw attribuut `laadslots` op `sensor.ev_laadplan`.
- **Verbruiksprofiel per kwartier:** nieuwe grafiek onder het profiel per uur (werkdag en weekend, kWh per kwartier, met de geleerde vorm binnen het uur). Attributen `verbruik_per_kwartier_werkdag_kwh` en `_weekend_kwh` op `sensor.zendure_forecast_grafiek`.

**Diagnose: Flash-teller (16-11)**
- `sensor.zendure_flash_schrijfacties` (diagnose-export-pakket) telt hoe vaak de Zendure per dag naar *Opslaan in Flash* gaat; `per_dag` bewaart 14 dagen en staat in de export (`flash_schrijfacties`). Regel *Omzetten naar Flash (vandaag)* in het blok Diagnose-export.

**Na de test van 17-11**
- Keuzelijsten sensor-herkenning: geen *Template variable warning* meer bij een herstart.
- Diagnose-export: ook `sensor.forecast_zon_maandmeting` en `sensor.hvac_vermogen_uit_teller` met attributen.

**Tools (16-11)**
- `tools/planner_sim.py` en `vergelijk.py` werken weer met de planner van 2026.11.7 (`integration_entities` e.d. nagebootst).

**Fix: zonnebonus alleen overdag, over kale marktprijs + opslag (zoals Zonneplan)**
- De bonus teruglevering (nu **Zonnebonus % (overdag)**) telde over de marktprijs **inclusief** btw en de hele dag. Zonneplan geeft de zonnebonus over de kale marktprijs (zonder btw) plus de verkoopvergoeding, alleen tussen zonsopkomst en zonsondergang en alleen als dat bedrag positief is.
- Nu: zonnebonus = bonus % × max(kale marktprijs + opslag teruglevering, 0), alleen als de zon op is (`sun.sun`; voor kwartieren in de planning en de besparing het midden van het kwartier tussen zonsopkomst en zonsondergang).
- Voorbeeld Zonneplan (10%, opslag €0,02, marktprijs €0,20384 incl. btw): 's avonds €0,3347 (was €0,3571), overdag €0,3535.
- Geldt voor de terugleverprijs, *Niet terugleveren bij negatieve prijs*, *Accu ontladen bij negatieve prijzen*, *Accu ontladen bij zonoverschot* en de besparing.

**Fix: Solcast-detail voor vandaag met Nederlandse entiteitnamen**
- Met HA in het Nederlands heet de Solcast-sensor `…_resterende_voorspelling_vandaag`. De planner zocht de detailvoorspelling van vandaag alleen bij de Engelse naam (`…_remaining_today` → `…_today`), en vond met de Nederlandse naam niets. Gevolg: geen zon voor de rest van vandaag in de Plan Tijdlijn, de laadpercentage-lijn liep overdag leeg en de pad-check rekende met *zonsopkomst + 3 uur*. Nu ook `…_voorspelling_vandaag`, en als vangnet alle Solcast-sensoren (alleen als je Solcast gebruikt). Ook in de diagnose-export.

**Accu ontladen bij negatieve prijzen: nu actief terugleveren**
- Schakelaar heet **Negatieve prijzen (terugleveren voordat)**. Zit er bij het begin van een venster met negatieve terugleverprijs meer in de accu dan het doel (ruimte voor het verwachte zon-overschot), dan levert de accu het verschil **met vol vermogen** terug, in de kwartieren met de hoogste positieve terugleverprijs vóór het venster, tot het doel gehaald is. Eerst hief hij alleen vasthouden op en beperkte hij netladen.
- Telt nu ook mee als de ochtendzon de accu vóór het venster al vol zou maken (wat er niet meer in past, moet er vooraf uit). Eerst deed vooraf ontladen dan niets.
- Planner: attributen `vooraf_terugleveren_nu`, `vooraf_terugleveren_kwh`, `vooraf_terugleveren_slots`. `binary_sensor.forecast_zonoverschot_terugleveren` staat ook aan bij terugleveren vóór negatieve prijzen (attribuut `reden`); de automation-tak terugleveren doet beide. Plan vandaag: regel **Negatieve prijzen** met venster, doel en terugleveren.

**Nieuw: accu ontladen bij zonoverschot (terugleveren vóór de zon)**
- Schakelaar **Zonoverschot** (`input_boolean.zonoverschot_ontladen`) in Forecasting Configuratie (Accu ontladen en Negatieve Prijs), onder *Accu ontladen bij*. Standaard uit.
- Vult de zon de accu straks toch vol, dan levert de accu wat het huis tot de zon niet nodig heeft (plus marge) vóór de zon terug aan het net: in de kwartieren met de hoogste terugleverprijs, met het maximale ontlaadvermogen. Voorbeeld: accu 40%, 20% nodig tot de zon, de zon vult de accu vol → ongeveer 20% terugleveren in de duurste kwartieren vóór de zon.
- Alleen als het loont: terugleverprijs nu > terugleverprijs tijdens de zon / rendement (+ €0,01). Niet als er vóór de zon netladen gepland is, en alleen met een zon-detailvoorspelling (Solcast of Helios). Zonder ingevulde betrouwbaarheid telt 75% van het verwachte overschot.
- Planner: attributen `zonoverschot_*` (kWh, kwartieren, zon vanaf, prijs tijdens de zon, grensprijs, opbrengst); `binary_sensor.forecast_zonoverschot_terugleveren`. Automation: nieuwe takken *Dynamisch NOM + Forecasting terugleveren bij zonoverschot* (Gielz' `zendure_snel_ontladen`, stopt bij geen kwartier meer of minimale SOC) en *… terugleveren controle* (na een herstart). Gielz' *Dynamisch ontladen controle* geldt niet in Forecasting-modus.
- Plan vandaag: regel **Terugleveren vóór de zon** met kWh, tijden, prijs en geschatte opbrengst. De Plan Tijdlijn toont het terugleveren in rood.

**Configuratie makkelijker**
- **Sensoren automatisch herkennen:** de set zoekt zelf de sensoren voor de vijf sensorvelden in Forecasting Configuratie (Basis):
  - *Zon resterend vandaag* en *Zon morgen*: Solcast, daarna Helios Forecast, daarna Forecast.Solar.
  - *Zonnepanelen productie sensor*: de totaal-teller (kWh) van een omvormer-integratie (SolarEdge, Enphase, Growatt, SMA, Huawei, Fronius, GoodWe, Solax, Solarman, APsystems, Hoymiles e.a.), daarna HomeWizard- of Shelly-meters met zon/pv/omvormer in de naam.
  - *Net import/export teller*: HomeWizard P1, DSMR-integratie, P1 Monitor, SlimmeLezer (ESPHome), DSMR Reader; daarna Shelly-energiemeters (Pro 3EM, 3EM, EM). Tarief 1 + 2 of per fase als komma-lijst.
  - **Eén kandidaat:** een leeg veld wordt ingevuld met de volledige sensor (een Shelly alleen als de naam op het net wijst, bv. *Hoofdmeter*). Een zelf ingevuld veld blijft staan; elke invulling staat in het logboek.
  - *Afwijkende P1 Sensor* (veld van Gielz, vermogen in W): een Zendure P1-meter via de lokale API (eigen REST-sensor met *zendure* en *p1* in de naam, bv. `sensor.p1_zendure_api`), daarna HomeWizard P1 (integratie) en Shelly Pro 3EM (totaal vermogen). Automatisch invullen alleen als Gielz' HomeWizard P1 via het IP-adres geen waarde geeft, zodat de NOM-sturing niet ongevraagd van bron wisselt. Gielz' eigen P1-sensoren tellen niet mee.
  - *Dynamisch Nordpool Sensor* (veld van Gielz): `sensor.nordpool_kwh_nl_eur_5_09_0` uit het Nordpool-pakket heeft voorkeur, daarna andere Nord Pool-sensoren (HACS) met `raw_today`, behalve de kale marktprijs-sensoren (5_10_…).
  - **Meer kandidaten:** onder het veld verschijnt een keuzelijst **↳ Kies uit de gevonden sensoren**; kiezen schrijft de sensor in het veld.
  - Nieuw: `sensor.forecast_sensor_kandidaten` (per veld de kandidaten, ook in de diagnose-export), `select.forecast_kies_…` (5 keuzelijsten), automatisering `forecast_sensoren_invullen` (vervangt het invullen van alleen de zon-sensoren uit de testversie).
- **Net-tellers:** worden ze automatisch herkend (HomeWizard, SlimmeLezer, DSMR), dan verbergt het dashboard de invoervelden en toont het welke sensor gebruikt wordt (*Net import teller (automatisch herkend)*). Nieuwe `binary_sensor.forecast_net_import_teller_automatisch` en `..._export_...` (attribuut `sensoren`).
- **Geen "unknown" meer in lege invoervelden:** een veld dat nooit is ingevuld wordt leeg gemaakt (niet bij Gielz' eigen velden). Zon-velden en net-tellers die nog leeg zijn, tonen **(graag invullen)**.
- **Extra planner laadmarge %** heette *Batterij laadmarge %*.
- Het blok heet nu **Forecasting Configuratie (Accu ontladen en Negatieve Prijs)**. Bovenaan staat **Accu ontladen bij** met de schakelaars **Negatieve prijzen** (was *Vooraf ontladen*, zelfde entiteit) en **Zonoverschot**; daaronder **Negatieve prijs** met *Niet terugleveren bij negatieve prijs*.
- **Geen "(0 = …)" meer:** de standaardwaarde staat nu echt in het veld: *Kalibratie na dagen* 21, EV *Laadvermogen kW* 2,3, *Drempel W* 300, *Klaar om* 07:00, HVAC *Drempel vermogen W* 50, *Betrouwbaarheid zonvoorspelling %* 100. Die 100 telt niet als *ingevuld*: zonder eigen waarde rekent vooraf ontladen nog met 75% van het zon-overschot. De maandvelden heten nu *Januari %* enz.; 0 blijft daar *de algemene waarde*. Zet je een veld op 0, dan komt de standaardwaarde terug (automatiseringen `forecast_standaardwaarden`, `ev_standaardwaarden`, `hvac_standaardwaarden`).
- **Maandwaarde automatisch invullen** (was *Maandwaarde niet automatisch invullen*, `input_boolean.forecast_betrouwbaarheid_automatisch`) staat standaard aan. Had je de oude schakelaar aan (niet invullen), zet de nieuwe dan na de upgrade uit.
- **Kalibratieladen** is nu een aan-schakelaar (was *Kalibratieladen uit*) en staat standaard aan, ook als je hem eerder uit had gezet: zet hem na de upgrade zo nodig opnieuw uit.
- **Melding ontbrekende kaarten:** mist apexcharts-card, card-mod of button-card (herkend via HACS), dan zegt het dashboard welke je moet installeren.
- **Upgrade-melding:** past het dashboard niet bij de versie van de pakketten, dan zegt het plan wat je moet vervangen (dashboard plakken of pakketten vervangen). Staat er een nieuwe versie op GitHub, dan staat dat er ook.

**Laadvermogen: de ingestelde waarde**
- De planner rekent nu met het **Max. Oplaadvermogen** van Gielz (`input_number.zendure_2400_ac_max_oplaadvermogen`). Het gemeten laadvermogen kwam ondanks de reparaties steeds te laag uit (aanloop, wisselende zon, balanceren; bv. 1,4–1,6 kW bij 2,4 kW echt), waardoor hij te veel kwartieren plande. De meting (nu het 90e percentiel) staat alleen nog ter informatie bij Verzamelde gegevens.

**Plan op het dashboard duidelijker**
- *Plan van vandaag loopt tot* zonder de vaste uitleg erachter.
- *Verwacht verbruik tot einde overbrugging*: nu met de opsplitsing accu nu + zon naar de accu + gepland laden (na verlies), en hoeveel het huis direct inkoopt.
- Laadblokken van vannacht ná middernacht staan niet meer bij *Vandaag* als er een indicatie voor morgen is (om 00:00 plant hij opnieuw). Bij *Morgen* heten de laadregels *Voorlopige planning: laden morgen …*.
- *Prijs nu* weg (staat al in de grafiek en de badges); houdt de accu vast, dan staat de reden in de regel **Accu houdt nu vast**.
- **Planning** en **Morgen**: duidelijk dat na middernacht opnieuw gepland wordt voor de dure uren van morgen, en dat de indicatie voor morgen het laden van vannacht vervangt.
- **Verzamelde gegevens:** nieuwe regel **Verbruik per dag** (kWh per weekdag uit het profiel). Het eigen profiel per weekdag toont hoeveel weken gemeten zijn (*ma 1/3*) in plaats van *0 van 24 geleerd*.

**Grafieken**
- **Plan Tijdlijn:** de kolommen staan nu in hun eigen kwartier (eerst gecentreerd op het begin, een halve kolom te vroeg t.o.v. de verbruikslijn en de tijd). De tijdlabels onderaan zijn annotaties op het exacte tijdstip (03:00, 06:00 …, dagnaam bij middernacht); eerder kon de onderste rij verschuiven (bv. rond 12:00).
- **Verbruiksprofiel:** de kolom van een uur staat tussen dat uur en het volgende. De legenda toont geen *0,6 uur* meer (dat was de laatste staaf met de eenheid van de profielsensor). Nieuwe tweede grafiek **verbruik per dag**: verwacht verbruik per weekdag in kWh (groen werkdag, grijs weekend).

**Upgraden**
- Vervang **alle** bestanden (ook de optionele pakketten die je gebruikt en de automation), **herstart** Home Assistant (nieuwe helpers) en plak het dashboard opnieuw via de Raw configuratie-editor. Past het dashboard niet bij de pakketten, dan meldt de plan-kaart dat.
- **Na de herstart nalopen:**
  - *Kalibratie na dagen*: een eerder ingestelde waarde blijft staan; zet hem op 21 als je de nieuwe standaard wilt.
  - *Kalibratieladen* staat weer aan, ook als je hem uit had: zet hem zo nodig opnieuw uit.
  - *Maandwaarde automatisch invullen* staat aan: had je de oude schakelaar *niet automatisch invullen* aan, zet de nieuwe dan uit.
  - *Marktprijs sensor is* toont nu wat de set uit de sensornaam haalt (bv. *incl. 21% btw*); geen instelling meer.
  - Besparing: vul het vaste terugleveringstarief voor 2027 in (*Vast contract tarief teruglevering (zonder saldering)*).
  - De sensorvelden worden waar mogelijk vanzelf ingevuld; een veld dat je zelf invulde blijft staan.
- **Kan weg** (verweesd, als HA ze nog toont): `input_boolean.forecast_tonen_op_dashboard`, `input_boolean.forecast_kalibratie_uit`, `input_boolean.forecast_betrouwbaarheid_niet_automatisch`, `input_select.teruglevering_saldering`, `input_select.teruglevering_marktprijs_btw` en de automatisering `forecast_zon_sensoren_invullen` (uit een testversie).

## 2026.11.6 — gebaseerd op Gielz v20261113

**Fix dashboard: Forecasting Configuratie (Negatieve Prijs) altijd zichtbaar**
- Het blok verscheen alleen als *PV Tonen Op Dashboard* aan stond. Bij een Zendure zonder zon-ingangen (bv. 2400 AC+) staat die meestal uit, en dan ontbrak het hele blok, ook het deel voor de externe omvormer. Nu hangt het alleen af van het negatieve-prijspakket. De regel *PV-export uitschakelen bij negatieve prijzen* (Zendure Pro) blijft alleen zichtbaar bij een Zendure met zon-ingangen.

**Upgraden**
- Alleen het dashboard is in inhoud gewijzigd (de andere bestanden hebben een nieuw versienummer). Plak het dashboard opnieuw via de Raw configuratie-editor; vervang de andere bestanden en herstart voor het juiste versienummer.

## 2026.11.5 — gebaseerd op Gielz v20261113

**Bijgewerkt naar Gielz v20261113**
- Configuratie Versie en de automation-beschrijving staan op v20261113, zodat Gielz' releasecheck weer *Up-to-date* toont.
- **Totale Capaciteit** kent nu alle accutypes bij de SolarFlow 4000/3000 Mix-modellen (eerder alleen packType 70). Voor de 2400 AC verandert er niets.
- Automation: alleen schrijfwijze (`name: " "`, twee regels samengevoegd); werkt hetzelfde.
- **Bewust niet overgenomen:** Gielz leest `pvStatus` nu veiliger uit, maar gebruikt het nog wel. Deze set gebruikt `pvStatus` sinds 2026.11.4 helemaal niet meer (nieuwe Zendure-firmware meldt het onjuist); dat blijft zo.

**Slim vasthouden als eigen schakelaar**
- Nieuwe schakelaar **Slim vasthouden** (`input_boolean.forecast_slim_vasthouden`) in Forecasting Configuratie (Basis). Slim vasthouden (haalt de accu het niet, dan bewaart hij zijn lading voor de duurste kwartieren) hing tot nu toe aan *Niet ontladen in goedkoop dal*. Stond die uit, dan ontlaadde de accu 's ochtends bij lage prijzen en kocht het huis de avondpiek in. Slim vasthouden kost geen extra verlies en staat nu standaard **aan**, ook als de dal-schakelaar uit staat (eenmalig gezet na de upgrade; daarna blijft je keuze staan).
- De pad-check over de dag heen werkt met de dal-schakelaar **of** slim vasthouden.
- **Kleine bijlaadslots blokkeren slim vasthouden niet meer:** pas vanaf 0,5 kWh gepland netladen vóór het einde van het gat gaat slim vasthouden uit. Een restje telt mee in wat de accu kan leveren.
- **Nieuw: vasthouden tussen laadslots** (hoort bij slim vasthouden). Is er later een laadslot gepland en is de prijs nu lager dan dat slot na laad- en ontlaadverlies (prijs slot / rendement), dan levert de accu nu niet: wat hij nu levert, moet daar met verlies weer worden bijgeladen. Voorkomt dat de accu 's nachts tussen twee laadblokken ontlaadt en daarna duurder wordt bijgeladen. Attribuut `tussen_laden_vasthouden`.

**Laden in Dynamisch NOM + Forecasting**
- **Opgelost: "laden gestart" elke 2 minuten terwijl de accu ontlaadt.** Gielz' controle *Dynamisch laden loopt status is foutief* zette het laden na 30 seconden uit als het geen goedkoopste periode van Gielz was, ook als de planner een laadslot had. Daarna begon de planner na 2 minuten opnieuw. De controle geldt nu niet meer in Dynamisch NOM + Forecasting.
- **Nieuw: Forecasting-laadcontrole.** Loopt het laden nog terwijl de planner al een minuut geen *Laden* meer zegt (bv. na een herstart van Home Assistant midden in een laadslot), dan stopt de automation het laden en gaat terug naar NOM.

**Gemeten laadvermogen zonder balanceer-staart**
- `sensor.forecast_netladen_vermogen` meet alleen nog tot 10% onder het maximale laadpercentage. Aan het eind van een lading zakt het vermogen (balanceren tussen de accu's); dat trok het gemeten laadvermogen omlaag (bij een gebruiker 559 W bij 2,4 kW), waardoor de planner met veel te veel kwartieren rekende.
- *Gemeten Laadvermogen* gebruikt nu de mediaan in plaats van het gemiddelde. Oude lage metingen vallen binnen 14 dagen weg; sneller met *Verbruiksgegevens resetten* (wist nu ook de laadvermogen-metingen).
- **Gemeten aan de Zendure, alleen tijdens netladen.** Het laadvermogen was het laagste van P1-import en laden. Met zon van een andere omvormer (bv. SolarEdge) is de import lager dan wat de Zendure laadt, en telde ook laden uit zon mee: de mediaan kwam uit op 1,3 kW bij 2,4 kW echt, en de planner plande dan bijna twee keer zoveel kwartieren. Nu telt alleen het laadvermogen van de Zendure terwijl *Dynamisch laden loopt* aan staat (laden door Forecasting of Gielz).

**Invoer en herkenning**
- **Invoervelden opgeschoond:** een nieuwe automatisering zet ingevulde entiteiten om naar kleine letters zonder spaties (bv. `Sensor .solcast_…` van autocorrectie op een telefoon wordt `sensor.solcast_…`). Geldt voor de forecasting-, negatieve-prijs-, Nordpool-, EV- en HVAC-velden en Gielz' Nordpool- en afwijkende P1-sensor. Staat in het logboek.
- **HomeWizard in een Nederlandstalige Home Assistant** wordt nu automatisch herkend (`sensor.p1_meter_energie_import` / `_export`).
- **Melding op het dashboard** (tab Zendure, Forecasting) als de zonnepanelen-teller of een eigen net-teller niet naar een bestaande sensor wijst.
- **Verbruiksprofiel leert door zonder geldige zonnepanelen-teller:** is het veld leeg of bestaat de sensor niet, dan rekent het profiel met 0 zonproductie (eerder stopte het leren helemaal). Valt de teller even weg, dan blijft de vorige meting staan in plaats van te verdwijnen.
- **Opslag teruglevering:** bereik nu −0,50 tot 0,50 €/kWh (was −1 tot 1) en een waarschuwing in Forecasting Configuratie (Negatieve Prijs) bij een opslag buiten −0,10 tot 0,10. Een opslag van −1,00 maakte de terugleverprijs altijd negatief en blokkeerde teruglevering permanent.
- **Diagnose-export, foutlog:** lange meldingen houden begin én eind (de oorzaak van een templatefout staat achteraan; eerder werd alles na 400 tekens afgekapt).
- README: bij Diagnose-export duidelijker dat het pakket `system_log: fire_event: true` zelf aanzet.
- **Diagnose-export:** `meta.ontbrekende_helpers` (verwachte instellingen die niet bestaan) en `meta.ingevuld_maar_bestaat_niet` (ingevulde entiteiten die niet bestaan).

**Verbruiksprofiel per weekdag**
- Het verbruiksprofiel leert nu ook **per weekdag** (attributen `per_dag` / `n_per_dag`, 0 = maandag). Zo ziet de planner thuiswerkdagen. Elke weekdag komt één keer per week langs; zolang een uur van die dag minder dan 3 metingen heeft, mengt de planner hem met het werkdag- of weekendprofiel (1 meting = een derde). Feestdagen die als weekend tellen, leren niet mee per weekdag. Bestaande gegevens blijven: het werkdag/weekendprofiel is de start.
- *Verzamelde gegevens* toont per weekdag hoeveel uren geleerd zijn.

**Herberekenen elk kwartier**
- De planner rekent elk kwartier (net na de prijswissel) in plaats van elke minuut, en daarnaast direct bij wijzigingen in instellingen, prijzen of het laadpercentage (zodat laden stopt als de accu vol is). De knop **Herberekenen** werkt zoals altijd.

**Betrouwbaarheid zonvoorspelling per maand**
- 12 maandvelden (0–150%, 0 = niet ingevuld: dan de algemene betrouwbaarheid). Zichtbaar met **Betrouwbaarheid per maand tonen** in Forecasting Configuratie (Basis).
- Nieuwe `sensor.forecast_zon_maandmeting`: telt elke dag de werkelijke zon (zon-teller) tegen de voorspelling van de dag ervoor ("Zon morgen sensor"). State = verhouding deze maand (%). Na afloop van een maand (minstens 10 dagen en 5 kWh voorspeld) vult een automatisering de gemeten waarde in het veld van die maand in, voor volgend jaar. Uitzetten met **Maandwaarde niet automatisch invullen**.
- Is er voor de huidige maand een waarde ingevuld, dan toont het dashboard in plaats van het algemene veld de betrouwbaarheid die nu geldt (`sensor.forecast_betrouwbaarheid_nu`, met `binary_sensor.forecast_betrouwbaarheid_maand_ingevuld`). Het algemene veld geldt alleen voor maanden op 0.
- **Zonkrediet vervalt** (Forecasting Configuratie (Negatieve Prijs)). Vooraf ontladen telt het zon-overschot nu volledig als er een betrouwbaarheid is ingevuld (per maand of algemeen; die zit dan al in de voorspelling), en anders voor 75%.

**Kalibratieladen**
- De Zendure kalibreert (SOC en balanceren) als de accu 100% haalt. Met de forecasting gebeurt dat in de winter zelden. Nieuw: **Kalibratie na dagen** (0 = 14) en **Kalibratieladen uit**.
- Vanaf de helft van de drempel (dag 7) wacht de planner op een zonnige dag (vult de zon de accu vandaag of morgen, dan doet hij niets). Op de drempel (dag 14) laadt hij de accu tot 100% uit het net in de goedkoopste kwartieren van vandaag en morgen, buiten het rendementsfilter (het is onderhoud). Gaat vanzelf uit zodra Gielz' *Laatste Kalibratie* een nieuwe kalibratie ziet.
- *Plan vandaag* toont een regel **Kalibratie** met het aantal dagen en wat de planner doet. Staat *Max. Laadpercentage* onder 100%, dan meldt hij dat (kalibratie gebeurt alleen bij 100%).

**Plan Tijdlijn**
- Prijs: gepland laden uit het net is nu **blauw** (was groen), net als in de rij Accu.
- Accu: het laadpercentage staat op een eigen as waarvan 0% op de nullijn van de kW-kolommen valt; de lijn komt er niet meer onder.
- Net: **blauw** = accu laden uit het net, **paars** = huis uit het net, **grijs** = teruglevering.
- Tijdas: labels elke 3 uur op hele uren (03:00, 06:00, 09:00 …), middernacht als dagnaam, en een stippellijn bij elke middernacht in alle vier de rijen.

**Pad-check heet nu "Planning"**
- Nieuwe tekst, bijvoorbeeld: *Planning: zonder bijladen is de accu vandaag rond 08:21 leeg. Tot morgen 01:45 zou het huis dan 9,5 kWh inkopen, waarvan 7,9 kWh duur (gem. €0,428). Daarom 5,5 kWh laden 02:30–05:00 (10 kwartieren); 3,7 kWh ruimte blijft vrij voor de zon.* Duidelijk dat de inkoop zónder bijladen is, en waarom niet alles wordt bijgeladen (ruimte voor de zon).
- Het tijdstip *leeg* is het begin van het tekort (nieuw attribuut `padcheck_gat_start`). Eerder stond hier het leeg-moment mét slim vasthouden, dat ná het einde van het tekort kon liggen (*morgen rond 22:34 leeg … tot morgen 09:00 0,2 kWh inkopen*).
- Getallen in het plan en bij *Verzamelde gegevens* met een komma (NL).

**Upgraden**
- Vervang alle bestanden (in inhoud gewijzigd: `zendure_gielz1986_nl.yaml`, `zendure_forecasting.yaml`, `zendure_negatieve_prijs.yaml`, `zendure_export.yaml`, de automation en het dashboard; de andere alleen het versienummer) en **herstart** Home Assistant (nieuwe helpers). Plak het dashboard opnieuw via de Raw configuratie-editor.
- **Gemeten laadvermogen opnieuw beginnen** (aanbevolen als *Gemeten Laadvermogen* duidelijk lager staat dan je echte laadvermogen): Ontwikkelhulpmiddelen → Acties, `recorder.purge_entities` met `entity_id: sensor.forecast_netladen_vermogen` en `keep_days: 0`; ~15 seconden later `statistics.reload`. Tot de volgende netlading rekent de planner met je ingestelde laadvermogen.
- Na de herstart staat *Slim vasthouden* aan. Wil je het gedrag van vóór deze versie met de dal-schakelaar uit, zet *Slim vasthouden* dan uit.
- Had je een zonkrediet ingesteld: dat veld bestaat niet meer (`input_number.negatieve_prijs_vooraf_zonkrediet` kan weg). Vul eventueel de betrouwbaarheid per maand in.
- Kalibratieladen staat aan (na 14 dagen zonder 100%). Uitzetten met *Kalibratieladen uit*.

## 2026.11.4 — gebaseerd op Gielz v20261007

**Fix voor nieuwe Zendure-firmware** *(vooruitlopend op Gielz)*
- Met de nieuwe Zendure-firmware klopt het veld `pvStatus` niet meer. Daardoor rekende *Zendure 2400 AC Vermogen Aansturing* ook zonder zon met de PV-velden en gaf een verkeerd accuvermogen door aan de planner, NOM en negatieve prijs.
- *Vermogen Aansturing* en de PV-sensoren (*PV Naar Huis*, *PV Totaal*, *PV Naar Batterij*) bepalen nu alleen uit `solarInputPower > 0` of `gridOffPower < 0` of er zon binnenkomt. De oude regels staan als Jinja-commentaar in `zendure_gielz1986_nl.yaml`.
- Werkt ook op de oude firmware. Na het bijwerken Home Assistant herstarten (REST-sensoren).

## 2026.11.3 — gebaseerd op Gielz v20261007

**Nieuw: elektrische auto** *(optioneel pakket)*
- Nieuw pakket `optional packages/zendure_ev.yaml` en een blok **Configuratie (EV)** op de tab Configuratie. Voor een lader zonder eigen aansturing (grannylader, of een wallbox achter een slimme schakelaar) met een vermogensmeting, bv. een Shelly 1PM of Pro 1PM in de groep van de lader.
- **Accu niet in de auto ontladen:** de NOM-ontlaadblokken trekken het laadvermogen van de auto (`sensor.ev_ontlaad_correctie`, boven een drempel van standaard 300 W) af van de P1-meter. De accu voedt dan alleen het huis; de auto laadt uit het net of de zon. Geldt altijd, ook zonder laadsessie.
- **Planner:** het laden van de auto telt niet meer mee in het verbruiksprofiel (per uur en per kwartier), het gemiddelde dagverbruik en het zelfverbruik van de zon. Een laaddag trekt de verwachting voor de accu dus niet scheef.
- **Laadsessie** (met een ingevulde schakelaar): kies het laadmoment en de benodigde kWh. *Nacht (goedkoopste uren)* zet de lader alleen aan in de goedkoopste prijsslots tot *Klaar om* (prijzen van morgen nog onbekend: patroon van vandaag, rond 14:00 opnieuw gepland). *Overdag (zon)* laadt zolang de zon op is; de planner haalt die kWh van het zon-overschot voor de accu af en laadt het tekort op het goedkoopste moment uit het net. Klaar of tijd voorbij: laadmoment terug naar Uit en de lader weer aan.

**HVAC nu in de publieke set** *(optioneel pakket)*
- `optional packages/zendure_hvac.yaml` (en `zendure_hvac_global.yaml`) staat nu ook in de publieke set: niet ontladen terwijl de airco draait. Er is geen aparte complete set meer.
- De automation controleert de airco met een template, zodat alles ook zonder het HVAC-pakket blijft werken.
- De schakelaar *HVAC Instellingen Tonen* is vervallen (zie hieronder).
- **Instellen per modus in plaats van per uur:** de tijden *Alleen laden vanaf/tot* zijn vervallen. Nieuw `sensor.hvac_modus` (Uit, Stand-by, Verwarmen, Koelen, Drogen, Ventileren, Auto) uit de modus en `hvac_action` van de climate-entiteit. Per modus zet je aan of ontladen toch mag, bv. Koelen aan (zomer, zon genoeg) en Verwarmen uit (winter, geen zon). Standaard is elke modus geblokkeerd.
- **Stand-by telt niet:** staat de airco op temperatuur (`hvac_action` idle), dan ontlaadt de accu gewoon.
- `binary_sensor.hvac_ontladen_geblokkeerd` heeft een attribuut `reden`, ook zichtbaar in Forecasting Configuratie (HVAC).
- **Nieuw: aanpak *Airco niet uit accu*** (keuzelijst **Aanpak**, `input_select.hvac_aanpak`). Mag de airco in de huidige modus niet uit de accu (`binary_sensor.hvac_niet_uit_accu`), dan kies je wat er gebeurt: *Niet ontladen* (standaard, zoals voorheen: ontladen stopt helemaal) of *Airco niet uit accu*: de NOM-ontlaadblokken trekken het vermogen van de airco af van de P1-meter, net als bij de auto (`sensor.hvac_ontlaad_correctie`). De accu voedt dan de rest van het huis gewoon. Vereist een vermogensmeting: nieuw veld **Vermogen sensor** (`input_text.hvac_vermogen_sensor`, W of kW, bv. een Shelly; leeg = de HVAC sensor als dat een vermogenssensor is). Zonder meting geldt *Niet ontladen*.
- **kWh-teller als vermogensmeting:** heeft de airco alleen een energieteller (bv. *Energieverbruik totaal* van de airco-integratie), vul die dan in bij **Vermogen sensor**. Het vermogen wordt uit de stappen van de teller berekend (`sensor.hvac_vermogen_uit_teller`): laatste stap gedeeld door de tijd sinds de vorige stap of sinds de airco aanging, zakt mee als er geen stap komt, 0 als de airco uit of in stand-by staat. Tot de eerste stap na het aangaan geldt het vermogen van de vorige keer. Neem de totaalteller, niet die per cyclus.
- **Nieuw: airco-verbruik apart tellen.** Zolang de airco niet uit de accu mag, telt zijn verbruik niet mee in het verbruiksprofiel (per uur en per kwartier), het gemiddelde dagverbruik en het zelfverbruik van de zon, net als de auto (`sensor.hvac_apart_totaal`, `..._uit_zon_totaal` en de 7-daagse cijfers; alleen met vermogensmeting, in beide aanpakken). De knop *Verbruiksgegevens resetten* wist ook deze tellers.
- **Opgelost:** een vermogenssensor in kW als HVAC sensor werd niet omgerekend, waardoor de airco onder de drempel bleef en als *Uit* telde.

**Negatieve prijs**
- **Marktprijs sensor automatisch:** met het Nordpool-pakket vult een nieuwe automatisering het veld *Marktprijs sensor* in met de kale Nord Pool-sensor (`sensor.nordpool_kwh_nl_eur_5_10_021`, of `..._5_10_0` met VAT: False) zodra het veld leeg is. Het veld laat dus altijd zien welke sensor gebruikt wordt; een eigen sensor blijft staan.
- **Dashboard Configuratie (Negatieve Prijs):** de terugleverprijs staat nu op een eigen regel onder de titel (overlapte op smalle schermen). De sectie Zendure Pro met **PV-export uitschakelen bij negatieve prijzen** is alleen zichtbaar bij een Zendure met zon-ingangen (Pro, Plus of Hyper, nieuwe `binary_sensor.zendure_heeft_pv_ingangen` uit Gielz' Productserie; onbekend = zichtbaar). Secties hernoemd: *Accu ontladen voor negatieve prijzen* en *Externe omvormer (optioneel) managen bij negatieve prijzen*.
- **Nieuw optioneel pakket Nordpool** (`optional packages/zendure_nordpool.yaml`): twee Nord Pool-sensoren, de all-in prijs voor levering (`sensor.nordpool_kwh_nl_eur_5_09_0`, voor Gielz Configuratie (Dynamisch)) en de kale marktprijs met btw voor teruglevering (`sensor.nordpool_kwh_nl_eur_5_10_021`, voor de Marktprijs sensor), met invoervelden voor energiebelasting, opslag leverancier en btw in het nieuwe blok Forecasting Configuratie (Nordpool). Nodig: de Nord Pool-integratie uit HACS. Heb je Nord Pool al zelf in YAML ingesteld met dezelfde instellingen, haal die dan weg.
- **Nieuw: Marktprijs sensor (teruglevering)** (`input_text.dynamisch_marktprijs_sensor`) in Forecasting Configuratie (Negatieve Prijs) en (Besparing). Is je Nordpool-sensor all-in (met energiebelasting, opslag en btw), vul hier een Nordpool-sensor met de kale marktprijs in: energiebelasting en opslag betaal je alleen bij levering. Zonder dit veld werd teruglevering dan te hoog gewaardeerd (bijvoorbeeld € 0,315 in plaats van € 0,128 per kWh) en sloeg *niet terugleveren bij negatieve prijs* pas aan als de marktprijs onder ongeveer -€ 0,13 zakte. Gebruikt door de terugleverprijs van nu (`sensor.zendure_terugleverprijs_nu`, attribuut `marktprijs_bron`), vooraf ontladen en de besparing. Leeg = zoals voorheen. Opslag levering mag dan op 0 blijven.
- Nieuwe schakelaar **Zendure Pro PV-export uitschakelen** (`input_boolean.negatieve_prijs_zendure_pv_export`): kies of de functie bij een negatieve prijs ook de PV-export van de Zendure Pro (zon-ingangen) uitschakelt via Gielz' *PV Export Uitgeschakeld*. Gaat vanzelf aan zodra je *Niet terugleveren* aanzet; uit = alleen de externe omvormers begrenzen, bv. bij een Zendure zonder zonnepanelen.
- De instellingen voor de Zendure Pro en de externe omvormer staan nu samen in één kaart.
- **Opslag en bonus teruglevering** (`input_number.besparing_dyn_opslag_teruglevering`, `..._bonus_teruglevering`) staan nu in `zendure_negatieve_prijs.yaml` in plaats van in het optionele besparingspakket, zodat de terugleverprijs ook zonder dat pakket klopt. Zelfde entiteiten: ingestelde waarden blijven bewaard. Op het dashboard staan ze, samen met de marktprijs-sensor, in Forecasting Configuratie (Negatieve Prijs) onder *Terugleverprijs*; Forecasting Configuratie (Besparing) toont ze niet meer dubbel, en *Dynamisch opslag levering* is daar verborgen als het Nordpool-pakket geladen is (die sensor is al all-in).
- **Nieuw: vooraf ontladen** (schakelaar *Vooraf ontladen*, modus Dynamisch NOM + Forecasting, zon-detailvoorspelling zoals Solcast nodig). Komt er een venster met een negatieve terugleverprijs en verwacht zon-overschot, dan zorgt de planner dat de accu bij het begin leeg genoeg is voor 75% van dat overschot. Dat percentage stel je in met **Zonkrediet** (`input_number.negatieve_prijs_vooraf_zonkrediet`, 0 = 75%): hoger = dieper ontladen en meer ruimte voor de zon, lager = voorzichtiger bij een te optimistische forecast. Zo kan meer zon de accu in en hoeft de omvormer minder te knijpen.
  - De accu ontlaadt daarvoor alleen voor het huis (geen teruglevering), in de duurste kwartieren vóór het venster: daar vervalt het vasthouden (goedkoop dal, slim vasthouden). Haalt hij het doel ook met overal ontladen niet, dan ontlaadt hij in alle kwartieren.
  - Netladen vóór het venster blijft alleen staan als het binnen de ruimte past (goedkoopste slots eerst), bv. 's nachts laden voor een dure ochtendpiek.
  - Laadt de zon de accu vóór het venster toch weer vol, dan doet hij niets. Min. SOC blijft altijd staan. Opslag en bonus teruglevering tellen mee in de terugleverprijs.
  - *Plan vandaag* legt uit wat hij doet; nieuwe attributen `vooraf_ontladen`, `vooraf_ontladen_nu`, `vooraf_venster_start`/`_eind`, `vooraf_zon_overschot_kwh`, `vooraf_doel_kwh`, `vooraf_verwacht_kwh`, `vooraf_grensprijs`, `vooraf_zonkrediet_pct` en `vooraf_netladen_vervallen`.

**Nieuw: diagnose-export** *(optioneel pakket)*
- Nieuw pakket `optional packages/zendure_export.yaml` en een blok **Diagnose-export** op de tab Configuratie. Met *Export downloaden* sla je één JSON-bestand rechtstreeks op je eigen apparaat op, met versies, actieve pakketten, alle instellingen, de stand van alle sensoren, de details van de planner, de verzamelde gegevens (alle tellers en 7-dagen-statistieken met hun attributen), de ingevulde externe sensoren en de status van de Zendure-automatiseringen. In Home Assistant wordt niets opgeslagen: `script.zendure_diagnose_export` geeft de export als antwoord terug en de browser maakt er een bestand van.
- Voor de knop is [button-card](https://github.com/custom-cards/button-card) (HACS) nodig; alleen dit blok gebruikt hem. Zonder button-card, of als downloaden in de app niet lukt: Ontwikkelhulpmiddelen → Acties → *Zendure Diagnose Exporteren* → Actie uitvoeren, en kopieer het antwoord.
- Het pakket verzamelt ook drie logs: elke regel die de automation in het logboek zet (laatste 50), elk kwartier een momentopname van modus, SOC, P1, vermogen, prijs en plan (laatste 24 uur) en waarschuwingen en fouten uit het HA-log die over deze set gaan (laatste 20). Daarvoor zet het pakket `system_log: fire_event: true` aan.
- IP-adressen en serienummers worden weggelaten. De automation hoeft niet aangepast te worden.
- Ook in de export: de tijdlijn van het plan (`sensor.zendure_forecast_grafiek`: per kwartier laden, accu, verbruik, zon en SOC) en de spread-sensoren van Gielz met hun attributen (`verschil_waarde`, gemiddelde goedkope en dure prijs), zodat je ziet wat de gebruiker op het dashboard ziet.
- Wordt de export te groot voor Home Assistant (256 kB), dan vallen eerst de grootste losse attributen weg; de attributen van de planner en `raw_today`/`raw_tomorrow` van Nord Pool als laatste. `meta.ingekort` noemt wat is weggelaten. Pas als dat niet genoeg is, blijven alleen de namen van de attributen over.
- De zon-detailvoorspelling (Solcast `detailedForecast`, compact: begin en verwachting per periode) gaat altijd mee, ook als de sensor verder te groot is, net als de `_today`-sensor waar de planner die voorspelling ook leest.

**Nieuw: verbruiksgegevens resetten**
- Knop **Verbruiksgegevens resetten** in Forecasting Configuratie (Basis), met een bevestigingsvenster. Wist het geleerde verbruiksprofiel (per uur en per kwartier) en de historie van 7 dagen (zonproductie, net, accu, gemiddeld gebruik, zelfverbruik; ook de auto als het EV-pakket geladen is). De planner rekent daarna eerst met startwaarden en leert alles opnieuw. De besparing en het gemeten laadvermogen blijven bewaard.
- Werkt via `input_button.forecast_verbruiksgegevens_resetten`: het profiel reset zichzelf, een nieuwe automation wist de tellerhistorie (`recorder.purge_entities`) en laadt de statistieken opnieuw (`statistics.reload`).

**Zonproductie: geen sprongen meer**
- `sensor.forecast_teller_zon_productie` telt nu de toename van je productiesensor op in plaats van de stand over te nemen, net als de P1-tellers. Een andere sensor invullen, een teller die even 0 meldt of terugspringt, of een vervangen omvormer telt niet meer als productie. Daardoor kon de zonproductie over 7 dagen (en dus het gemiddelde dagverbruik) veel te hoog uitvallen. Een genegeerde sprong staat in het attribuut `laatste_sprong`.
- Net na een reset (nog geen historie) rekent de planner niet meer met 7 dagen historie maar met de startwaarden.

**Netmeter: eigen kWh-tellers invullen**
- Twee nieuwe invoervelden in Forecasting Configuratie (Basis): **Net import teller** en **Net export teller** (`input_text.forecast_net_import_teller_sensor` / `..._export_...`). Voor meters die niet automatisch herkend worden, bv. een Shelly Pro 3EM (stroomtangen), P1 Monitor of DSMR Reader. Meerdere sensoren met een komma worden opgeteld (bv. tarief 1 en 2); Wh en MWh worden omgerekend. Leeg = automatisch herkennen zoals voorheen (SlimmeLezer, HomeWizard, DSMR-integratie).
- Zonder herkende of ingevulde teller rekent de set import en export uit het vermogen. Dat is minder nauwkeurig; *Verzamelde gegevens* toont dan *Berekend uit vermogen (geen kWh-teller gevonden of ingevuld)*.
- Een wissel van bron (automatisch ↔ ingevuld, of een andere sensor) geeft geen sprong in de net-tellers: het nieuwe attribuut `meter_sensoren` onthoudt welke sensoren de stand leverden.

**Planner: pad-check kijkt voorbij de nacht**
- Zodra de prijzen van morgen bekend zijn (rond 14:00), kijkt de pad-check niet meer alleen tot het begin van de goedkope uren van morgen (bv. 00:45), maar tot de zon van morgen het verbruik dekt. Een dure ochtendpiek telt daardoor al 's middags mee: is laden nu (na laad- en ontlaadverlies) goedkoper dan inkopen in die piek én goedkoper dan laden in de nacht, dan wordt nu bijgeladen. Is de nacht goedkoper, dan plant hij de nacht.
- Dekt de zon morgen het verbruik niet (winter), dan kijkt hij tot zonsopkomst + 3 uur: het gaat om de ochtendpiek, niet om de avond van morgen. Zonder detailvoorspelling (bv. Forecast.Solar) geldt zonsopkomst + 3 uur als zon-dekking.
- Bij het doorkijken telt de zon van vandaag mee voor het moment dat de accu leeg is (direct verbruik en overschot naar de accu).
- De energiebalans (overbrugging, scenario A/B) verandert niet; na middernacht en zolang de prijzen van morgen onbekend zijn, rekent de planner precies als voorheen. Rendementsfilter en minimale spread gelden ook hier.
- Nieuwe attributen `padcheck_horizon`, `padcheck_voorbij_nacht` en `padcheck_zon_dekt_morgen_vanaf`; *Plan vandaag* toont *voorbij de nacht*.

**Besparing: opgeslagen zonnestroom bij de zonnepanelen** *(optioneel pakket)*
- Het pakket houdt per kwartier bij hoeveel zonnestroom de accu in gaat en welk deel van de accu-inhoud zonnestroom is. Bij ontladen telt dat deel als zonnestroom, gewaardeerd tegen de prijs die het dan uitspaart. Opgeslagen zonnestroom telt daardoor bij **zonnepanelen** (zonder kosten), niet meer bij de accu.
- Tabel Overzicht: **zonnepanelen** met de deelregels *direct verbruik en teruglevering* en *opgeslagen in de accu*; **dynamische tarief**; **accu en slim laden** (wat overblijft: laden uit het net, het laad- en ontlaadverlies daarvan en stroom die nog in de accu zit); **Werkelijke kosten** (was *Werkelijk betaald*). Energietabel: regel *zon de accu in / uit* (kWh).
- Blok **Terugverdientijd** (was *Terugverdienen*): *Terugverdiend* met de deelregels *waarvan opgeslagen zonnestroom* en *waarvan slim laden*; de terugverdientijd zelf rekent zoals voorheen met alles wat de accu oplevert. Bij een negatieve opbrengst na meer dan een dag meten staat er nu *Nog geen terugverdientijd* in plaats van *Nog te weinig gegevens*, en de voortgang toont geen *-0,0%* meer.
- Attributen van de besparingssensoren hernoemd: `zon` → `zonnepanelen` (met `zonnepanelen_direct_en_teruglevering` en `zonnepanelen_via_accu`), `dynamisch_tarief` → `dynamische_tarief`, `accu` → `accu_en_slim_laden` (nu zonder de zonnestroom), `betaald` → `werkelijke_kosten`. Terugverdientijd: nieuw `waarvan_zonnestroom`, `waarvan_slim_laden`, `zon_aandeel_accu_pct`. Het totaal en de terugverdientijd veranderen niet.
- Telt vanaf de upgrade; eerdere kwartieren hebben geen opgeslagen zonnestroom en blijven bij accu en slim laden. De accu-inhoud op het moment van upgraden telt als stroom uit het net.

**Dashboard**
- **Optionele pakketten tonen zich vanzelf:** Forecasting Configuratie (Besparing), (EV), (HVAC) en Diagnose-export staan alleen op de tab Configuratie als het pakket geladen is. Ontbreekt `zendure_besparing.yaml`, dan toont de tab Besparing alleen een melding in plaats van lege kaarten.
- Nieuwe kaart **Optionele pakketten** op de tab Configuratie: per optioneel pakket of het geladen is (✅/➖), het bestand en wat het doet, met een link naar de uitleg.
- **Plan Tijdlijn** weer in de eerste kolom onder PV, als één kaart (`custom:mod-card`, card-mod nodig), zonder de losse kleurenregel eronder.
- Plan vandaag: regel over de kWh die de auto overdag nog van de zon vraagt.
- Laadblok dat al bezig is: *Plan vandaag* toont nu de resterende tijd (*nog 4 minuten*) bij de kWh die nog komen, in plaats van de hele 15 minuten. Attribuut `laadblokken`: `minuten` is bij een lopend blok de resterende tijd, nieuw veld `bezig`.
- `sensor.forecasting_versie`: attribuut `pakketten` (welke optionele pakketten actief zijn) vervangt `set`.

**Duidelijker wat optioneel is**
- Vereist zijn `zendure_gielz1986_nl.yaml`, `zendure_forecasting.yaml` en `zendure_negatieve_prijs.yaml`. Optioneel zijn `zendure_besparing.yaml`, `zendure_ev.yaml`, `zendure_hvac.yaml` en `zendure_export.yaml`.
- De README heeft een tabel **Pakketten**: per bestand vereist of optioneel, wat het doet, wat het nodig heeft en wat je mist zonder.
- **Optionele pakketten in een eigen map:** `zendure_besparing.yaml`, `zendure_ev.yaml`, `zendure_hvac.yaml` en `zendure_export.yaml` staan nu in `Dutch (NL) Integration/optional packages` (Global: `Global (EN) Integration/optional packages`), niet meer in `packages`. Wie de map `packages` kopieert, krijgt alleen de basis; optionele pakketten zet je er bewust bij.
- Elk pakket heeft bovenaan, onder de versiekop, de regel `# OPTIONEEL PAKKET` (met wat het nodig heeft) of `# VEREIST PAKKET`.

**Voor ontwikkelaars**
- Nieuwe map `tools` met een planner-simulatie: `planner_sim.py` rekent het plan buiten Home Assistant uit met de standen uit een diagnose-export, `vergelijk.py` zet twee versies van de planner naast elkaar op dezelfde export. Zie `tools/README.md`.

**Opgelost**
- **Minimale spread telde het verlies dubbel:** de planner trok eerst het laad- en ontlaadverlies van de dure prijs af en eiste daarna nóg de minimale spread. Bij 25% en een round-trip van 85% moest het dure kwartier zo'n 47% duurder zijn dan het laadkwartier, en op vlakke dagen werd niets gepland terwijl Gielz 35% spread toonde. Nu toetst de planner de minimale spread net als Gielz op het bruto prijsverschil (duur − goedkoop) / goedkoop, en daarnaast apart dat laden na verlies goedkoper blijft dan later inkopen. Geldt voor de laadslots van vandaag, de pad-check en de indicatie voor morgen.
- **Gemeten laadvermogen bijna nooit gebruikt:** *Forecast Netladen Vermogen* was alleen beschikbaar tijdens netladen, en *Forecast Gemeten Laadvermogen* (statistiek daarop) werd daardoor buiten het netladen *niet beschikbaar*. De planner rekende dan met het ingestelde laadvermogen en alleen tijdens het laden met het gemeten vermogen, waardoor het plan kon verschuiven zodra het laden begon. De sensor houdt nu zijn laatste meting (ook na een herstart).
- **Diagnose-export, foutlog:** dezelfde melding (bv. de recorder-waarschuwing over grote attributen) wordt samengevoegd tot één regel met van, tot en aantal, zodat hij de rest niet verdringt.
- **Na een herstart dagverbruik en zelfverbruik scheef:** de Zendure-tellers (laden, ontladen, laden uit zon) en *P1 export uit zon* waren tot het eerste kwartier na een herstart *niet beschikbaar*, omdat de Zendure dan nog geen vermogen had gemeld. De planner telde ze als 0: het dagverbruik zonder laden en ontladen van de accu en een zelfverbruik van 100%. Nu houden deze tellers (ook die van EV en HVAC) hun vorige stand zolang de bron even weg is, en gebruikt de planner bij een ontbrekende 7-dagen-sensor de vorige waarde (attributen `historie_7_dagen` en `historie_7_dagen_vorige_waarde`; de bron toont dan *deels vorige waarden*).
- **Diagnose-export, beslissingslog:** herhalingen van dezelfde melding (alleen de getallen anders, bv. *Ontladen balanceren* elke 5 s) worden samengevoegd tot één regel met van, tot en aantal. Zo beslaan 50 regels uren in plaats van een paar minuten.
- **Zonproductie altijd *niet beschikbaar*:** de nieuwe zon-teller miste twee variabelen, waardoor `sensor.forecast_teller_zon_productie` niet beschikbaar was, de 7-daagse zonproductie leeg bleef en de planner op startwaarden rekende (*Historie beschikbaar: 0 van 7 dagen*). Hersteld. Na een herstart 's nachts zonder stand wacht de teller tot de omvormer een waarde geeft, en de eerste keer begint hij bij de stand van de omvormer (sluit aan op de oude meetpunten).
- **Historie:** de planner neemt nu de grootste dekking van zonproductie, net-import en accu laden. Zonder zonnepanelen, of als de zon-teller even ontbreekt, telt de historie van de andere tellers.
- **Accu leeg op het dashboard** (Plan vandaag en de pad-check-regel) houdt nu rekening met de zon, slim vasthouden en vooraf ontladen, zoals het plan zelf. Eerder kon er "leeg om 21:20" staan terwijl de accu juist voor de ochtendpiek werd bewaard. Het plan zelf verandert niet.
- **Diagnose-export:** de export liep vast op datums in attributen (`TypeError: Type is not JSON serializable: datetime.datetime`, bv. bij Nord Pool of `last_triggered`); datums en andere objecten worden nu als tekst meegenomen.
- **Diagnose-export:** ingevulde velden met meerdere sensoren (komma-lijst, bv. eigen net-tellers) staan nu ook bij de externe sensoren.

**Upgraden**
- Vervang alle bestanden en **herstart** Home Assistant.
- **Minimale spread:** die betekent nu hetzelfde als bij Gielz (bruto, bv. 25%). Had je hem voor de planner verlaagd (bv. naar 3–6%) om het dubbele verlies te omzeilen, zet hem dan terug op je gewone waarde.
- **Let op, optionele pakketten verhuisd:** ze staan nu in de map `optional packages`. Kopieer je alleen de nieuwe map `packages`, dan blijven je oude `zendure_besparing.yaml`, `zendure_ev.yaml`, `zendure_hvac.yaml` en `zendure_export.yaml` in je eigen packages-map staan. Vervang die door de versies uit `optional packages`, of haal ze weg als je ze niet gebruikt. Een oude `zendure_besparing.yaml` naast de nieuwe `zendure_negatieve_prijs.yaml` geeft een configuratiefout (zie hieronder).
- Vervang `zendure_besparing.yaml` en `zendure_negatieve_prijs.yaml` altijd samen: staan beide versies door elkaar, dan zijn opslag en bonus teruglevering dubbel gedefinieerd en start Home Assistant de configuratie niet.
- Staat `zendure_negatieve_prijs.yaml` nog niet in je map `packages`, zet hem er dan bij: hij hoort nu bij de basis. De functie staat pas aan als je *Niet terugleveren bij negatieve prijs* aanzet.
- `zendure_besparing.yaml` is optioneel: wil je de tab Besparing niet, dan mag je hem weghalen. Opslag en bonus teruglevering staan sinds deze versie in `zendure_negatieve_prijs.yaml` en blijven dus gewoon werken; je vult ze in bij Forecasting Configuratie (Negatieve Prijs).
- Optioneel: kopieer `zendure_ev.yaml`, `zendure_hvac.yaml` en/of `zendure_export.yaml` (NL) of `zendure_ev_global.yaml`, `zendure_hvac_global.yaml` en/of `zendure_export_global.yaml` (Global) uit de map `optional packages` naar je map `packages`. Heb je zelf al `system_log:` in `configuration.yaml`, haal dan het blok `system_log` uit het exportpakket en zet daar `fire_event: true`. Gebruikte je de complete set: `input_boolean.hvac_tonen_op_dashboard` bestaat niet meer en kan weg.
- Gebruik je *Niet terugleveren bij negatieve prijs*: **Zendure Pro PV-export uitschakelen** gaat na de herstart vanzelf één keer aan. Zet hem uit als je Zendure geen zonnepanelen heeft.
- Optioneel: zet in Forecasting Configuratie (Negatieve Prijs) **Vooraf ontladen** aan (staat standaard uit).
- HVAC: na de update geldt de aanpak *Niet ontladen* (zoals voorheen). Wil je dat de accu het huis blijft voeden terwijl de airco draait, vul dan een **Vermogen sensor** in en kies *Airco niet uit accu*.
- Test eerst of je auto het laden hervat als de stroom terugkomt, voordat je de lader laat schakelen.
- Is je zonproductie of gemiddeld gebruik over 7 dagen te hoog door een eerdere sprong: druk na de update één keer op **Verbruiksgegevens resetten**.
- Staat bij *Verzamelde gegevens → Net* "Berekend uit vermogen", vul dan je eigen net-tellers in bij Forecasting Configuratie (Basis).

## 2026.11.2 — gebaseerd op Gielz v20261007

**Nieuw: niet terugleveren bij negatieve prijs** (optioneel)
- Nieuw pakket `packages/zendure_negatieve_prijs.yaml` en een blok **Configuratie (Negatieve Prijs)** op de tab Configuratie. Terugleverprijs per kwartier = marktprijs + bonus % (alleen bij een positieve marktprijs) + opslag teruglevering, met de tarieven uit Configuratie (Besparing) (`sensor.zendure_terugleverprijs_nu`).
- Is die negatief, dan zet de module Gielz' **PV Export Uitgeschakeld** aan en daarna weer uit. Laden uit zon en ontladen naar het huis blijven werken.
- **Externe omvormers (0, 1 of 2):** *Productielimiet* (SolarEdge, OpenDTU/Hoymiles, APsystems, Fronius) regelt elke 10 s op de P1-meter, alleen als de Zendure het overschot niet kan opnemen; *Exportlimiet* (GoodWe, Growatt) gaat naar 0; een `switch.*` gaat uit, een `script.*` krijgt `blokkeren: true/false`. Een tweede omvormer gaat helemaal naar het minimum. Alles wordt teruggezet zoals het was.

**Planner**
- **Verbruik per kwartier:** het verbruiksprofiel leert nu ook hoe het verbruik binnen elk uur over de vier kwartieren verdeeld is (werkdag en weekend apart, langzaam lerend). De planner gebruikt die vorm voor zon-dekking, *accu leeg*, pad-check, slim vasthouden, de indicatie van morgen en de tijdlijn; het totaal per uur en de energiebalans veranderen niet. Zolang de vorm nog weinig metingen heeft, rekent hij gelijk verdeeld zoals voorheen. Nieuwe attributen `verbruik_per_kwartier_bron` en `vorm_kwartier_aandeel_pct`; de profielsensor meet nu elk kwartier.
- **Slim vasthouden:** haalt de accu het einde van het gat niet en is er geen laadmoment meer, dan bewaart hij de lading voor de duurste kwartieren (via *Niet ontladen in goedkoop dal*). Nieuwe attributen `slim_vasthouden` en `vasthouden_grensprijs`.
- **Laadmarge in de pad-check:** de accu telt als leeg zodra alleen de marge over is, en is de accu leger dan de marge, dan wordt het tekort vóór de dure kwartieren bijgeladen (als dat loont).
- **Verbruiksprofiel tijdens het leren:** uren met nog te weinig metingen mengen de metingen die er zijn met het daggemiddelde, zodat een duidelijke avondpiek al meetelt.

**Dashboard**
- *Indicatie netladen morgen* vermeldt dat de laadmarge er nog niet in zit.
- *Verzamelde gegevens*: regel *Verbruik per kwartier*.
- Tab Besparing: melding *work-in-progress*.

**Upgraden**
- Vervang alle bestanden en **herstart** Home Assistant (nieuwe invoervelden en een sensor die nu elk kwartier meet).
- Optioneel: zet `zendure_negatieve_prijs.yaml` (NL) of `zendure_negative_price_global.yaml` (Global) in de map `packages` en zet in **Configuratie (Negatieve Prijs)** de schakelaar aan. Het blok staat onder Configuratie (PV) en is zichtbaar als *PV Tonen Op Dashboard* aanstaat.
- Het verbruik per kwartier leert vanzelf; in de eerste weken rekent de planner zoals voorheen.

## 2026.11.1 — gebaseerd op Gielz v20261007

**Nieuw: Besparing**
- Nieuw pakket `packages/zendure_besparing.yaml` en een tab **Besparing**. Elk kwartier wordt je verbruik verrekend tegen een vast tarief en tegen de dynamische prijs van dat moment, in zes situaties (zonder zon en accu, alleen zon, zon + accu; elk vast en dynamisch).
- Tegels *Vandaag, Deze maand, Dit jaar, Totaal*, een overzicht van waar de besparing vandaan komt (zon, dynamisch tarief, accu en slim laden), kosten per situatie, grafieken per dag en per maand, en de **terugverdientijd van de accu**.
- Invoervelden in **Configuratie (Besparing)**: vaste tarieven, opslag en bonus voor dynamisch, aanschafprijs van de accu en wat die al had terugverdiend.
- De tabellen worden opgemaakt met [card-mod](https://github.com/thomasloven/lovelace-card-mod) als die is geïnstalleerd; zonder card-mod werkt alles, alleen eenvoudiger opgemaakt.

**Planner**
- **Pad-check** stopte bij het eerste geplande laadslot, waardoor dure kwartieren later op de avond buiten beeld bleven. Hij kijkt nu van *accu leeg* tot de zon het verbruik dekt of tot het einde van de overbrugging.
- **Dal-blokkade in de pad-check:** staat *niet ontladen in een goedkoop dal* aan, dan rekent de pad-check ermee dat de accu in die dalen niets levert (dal per dag bepaald).
- **Indicatie van morgen** volgt dezelfde regels als de pad-check: welke dure kwartieren de accu dekt, wat het huis direct uit het net koopt en welke laadslots daarvoor nodig zijn. Nieuwe attributen `morgen_uit_accu_kwh`, `morgen_direct_net_kwh`, `morgen_netladen_balans_kwh`, `morgen_dure_kwartieren_kwh`; `morgen_laadmomenten` heeft nu ook `minuten` en `kwh`.
- **Laadblokken:** nieuw attribuut `laadblokken` (dag, start, eind, minuten, kWh, gemiddelde prijs) en `gepland_netladen_kwh`.
- De tellers voor import, export, zon en accu bevriezen nu elk kwartier (was elk uur), nodig voor de besparing per kwartier.

**Dashboard**
- Plan in gewone taal en de blokken *Vandaag* en *Morgen* herschreven: per laadblok wanneer, hoe lang, hoeveel kWh en tegen welke prijs; duidelijk wat uit de accu komt en wat direct uit het net; *Overbruggen tot* heet nu *Plan van vandaag loopt tot*.
- **Plan Tijdlijn:** prijskleuren zoals Gielz (groen = gepland laden, rood = de duurste periodes van Gielz, grijs = overig).
- Tegels *Forecast Instellingen* verwijderd; *Verbruiksprofiel* verplaatst naar sectie 2 (Import | Export); *Verzamelde gegevens* is een eigen kaart.

**Upgraden**
- Vervang alle bestanden en zet `zendure_besparing.yaml` (NL) of `zendure_savings_global.yaml` (Global) erbij in de map `packages`. **Herstart** Home Assistant (nieuwe invoervelden).
- Vul daarna bij **Configuratie (Besparing)** je tarieven en de accuprijs in. De besparing telt vanaf dat moment.

## 2026.10.2 — gebaseerd op Gielz v20261007

**Planner**
- **Verbruiksprofiel:** werkdagen onthouden langer (gewicht per nieuwe meting 0,2 → 0,1, geheugen ongeveer 2 weken), zodat één afwijkende dag minder invloed heeft; weekend ongewijzigd (gewicht 0,2, ongeveer 2,5 week).
- **Laadmomenten van morgen** als nieuw attribuut `morgen_laadmomenten`: de indicatieve laadslots van morgen, aaneengesloten kwartieren samengevoegd tot blokken met gemiddelde prijs.

**Dashboard**
- Blok *Morgen*: de laadmomenten staan achter *Indicatie netladen morgen*.
- Blok *Vandaag*: regel *Laadmarge* verwijderd (het is een instelling, zie Forecast Instellingen).
- *Verzamelde gegevens*: regel *Laadvermogen: ingesteld … gemeten …* verwijderd.

**Upgraden**
- Vervang alle bestanden (inhoudelijk zijn alleen `zendure_forecasting.yaml` en het dashboard gewijzigd, in de rest alleen het versienummer); herlaad daarna **Automatiseringen** en **Sjabloon-entiteiten** (Ontwikkelhulpmiddelen → YAML). Een herstart is niet nodig.

## 2026.10.1 — gebaseerd op Gielz v20261007

Eerste genummerde versie. Vervangt referentie `FC-20261027` en bevat alle aanpassingen sindsdien.

**Planner**
- **Pad-check:** berekent wanneer de accu leeg raakt en tot wanneer (eerste laadslot, zon die het verbruik dekt via de Solcast-detailvoorspelling, of einde overbrugging). Laadslots worden alleen gepland vóór het dure slot dat ze vervangen, en alleen als ze na round-trip-verlies goedkoper zijn. Werkt ook als er verder niets geladen hoeft te worden.
- **Verbruiksprofiel per uur**, apart voor werkdag en weekend (`sensor.forecast_verbruiksprofiel`), gebruikt voor overbrugging, accu leeg, zon-dekking en pad-check.
- **Rendement uit RTE totaal** (energiebalans van de accu), gelijk verdeeld over laden en ontladen. De 24-uurs momentmetingen vielen te laag uit.
- **Net-import en -export uit de P1-meter** (automatisch herkend: SlimmeLezer/ESPHome DSMR, HomeWizard P1, DSMR-integratie), net als het energiedashboard. Zonder meter berekend uit vermogen. Alle integratiesensoren van `trapezoidal` naar `left`.
- **Zelfverbruik zon en dagverbruik vanaf dag 1** berekend uit eigen metingen; invoervelden *Zelfverbruik zon (overwrite)* en *Standaard dagverbruik* verwijderd.

**Dashboard**
- **Plan in gewone taal** bovenaan het plan, en een duidelijkere pad-check-regel.
- **Plan Tijdlijn:** 36 uur vooruit per prijsslot in vier rijen (prijs, zon en verbruik, accu en laadpercentage, net), met compacte tooltip.
- Configuratie (Forecasting) opgeschoond (gemeten netlaadvermogen en de statusregel voor het dal eruit); bron van net-gegevens en rendement bij Verzamelde gegevens.
- **Versiebeheer:** `sensor.forecasting_versie`, `sensor.forecasting_releasecheck` en de releasenotes van deze uitbreiding in het dashboard.

**Upgraden**
- Vervang alle bestanden en **herstart** Home Assistant (nieuwe integratiemethode, verwijderde invoervelden en de GitHub-sensor vragen een herstart).
- De 7-daagse cijfers lopen in een week over naar de nieuwe P1-meterbron.
