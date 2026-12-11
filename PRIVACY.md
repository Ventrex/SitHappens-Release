# Privacy en AVG

Dit document beschrijft wat SitHappens wel en niet doet met camerabeelden. Het is
bedoeld voor gebruikers, IT, de privacy officer en de ondernemingsraad.

## Samenvatting

| Vraag | Antwoord |
|---|---|
| Gaat er iets naar internet? | **Nee.** Geen netwerkcode, netwerk geblokkeerd in het proces én door een Windows Firewall-regel. |
| Worden beelden opgeslagen? | **Nee.** Elk beeld wordt in het geheugen verwerkt en direct weggegooid. |
| Gezichtsherkenning / identificatie? | **Nee.** De app bepaalt alleen *waar* ogen, oren en schouders zijn, niet *wie* iemand is. Er worden geen biometrische kenmerken opgeslagen of vergeleken. |
| Wat wordt wel bewaard? | Instellingen, de afstelling (gemiddelde hoeken/verhoudingen van de goede houding) en totalen per dag en per uur (bijvoorbeeld "3 uur gemeten, 80% goed", "tussen 14 en 15 uur 50% goed") plus de langste goede reeks van de dag en je pauzes van die dag (begintijd en duur, bijvoorbeeld "12:05, 33 minuten", alleen of je in beeld was, niet wat je deed). Geen tijdstempels per melding. Alleen lokaal, in het eigen Windows-profiel. De gebruiker kan deze statistieken zelf exporteren (JSON) of wissen via *Privacy en gegevens*. Ze worden na 90 dagen automatisch opgeschoond. |
| Kan de werkgever meekijken? | **Nee.** Er is geen rapportage, geen centrale opslag en geen automatische export naar de werkgever. |
| Kan ik het uitzetten? | Ja: pauzeren (menu of Ctrl+Alt+Shift+P) of afsluiten. De app kan ook verwijderd worden. |

## Hoe een camerabeeld verwerkt wordt

1. De webcam levert ongeveer 2 beelden per seconde aan, in het werkgeheugen.
2. Een lokaal model (Google MediaPipe, meegeleverd in de app) zet het beeld om in
   coördinaten van punten zoals ogen, oren, neus en schouders.
3. Uit die punten worden hoeken en verhoudingen berekend, zoals "hoofd X graden
   voor de schouders".
4. Om te herkennen of de camera verplaatst is, houdt de app een heel klein
   (64×48 pixels), wazig, grijs randenbeeld van de **achtergrond** bij, met de
   persoon weggelaten. Dat staat alleen in het werkgeheugen, wordt nooit opgeslagen
   en verdwijnt bij het afsluiten.
5. "Op de telefoon kijken" en "hoofd op de hand" worden ook alleen uit deze punten
   afgeleid (hoofd omlaag, handpunt bij het gezicht). Er wordt geen telefoon of ander
   voorwerp in beeld herkend, en ook geen schermactiviteit of app-gebruik.
6. Het beeld wordt weggegooid. De berekende waarden worden alleen gebruikt om te
   bepalen of er een melding moet komen, en opgeteld tot dagtotalen.

Het enige moment waarop het camerabeeld zichtbaar is, is in het afstelscherm. Daar
zie je jezelf zodat je kunt controleren of je goed in beeld bent. Ook dat beeld
wordt niet opgeslagen.

## Opgeslagen bestanden

In `%APPDATA%\SitHappens` (alleen leesbaar voor de gebruiker zelf):

| Bestand | Inhoud |
|---|---|
| `settings.json` | eigen instellingen |
| `calibration.json` | referentiewaarden van de goede houding (hoeken, verhoudingen), geen beeld |
| `stats.json` | per dag: gemeten tijd, tijd met goede houding, aantal meldingen, tijd per houdingsprobleem. Wordt na 90 dagen opgeschoond. |
| `state.json` | technische status (bijvoorbeeld of de camera gedeeld kan worden) |

In `%LOCALAPPDATA%\SitHappens\sithappens.log` staat een technisch logbestand
(opstarten, camera aan/uit, fouten), zonder beelden of meetwaarden.

## Geen internet: drie lagen

1. **Geen code:** de app bevat geen netwerkfuncties. Een automatische test in de
   build controleert dat er geen netwerkmodules gebruikt worden.
2. **Blokkade in het proces:** bij het opstarten worden alle netwerkfuncties in
   het proces uitgeschakeld (`netguard.py`). De build controleert dat dit werkt.
3. **Windows Firewall:** de installatie voegt de regels *"SitHappens - geen
   internet (uit)"* en *"(in)"* toe, die al het verkeer van `SitHappens.exe`
   blokkeren. Controleren kan via *Windows Defender Firewall → Geavanceerde
   instellingen → Uitgaande regels*.

De modellen worden alleen tijdens het **bouwen** van de app gedownload (op GitHub)
en gecontroleerd met een vaste checksum. De geïnstalleerde app downloadt niets.

## Aandachtspunten bij gebruik op kantoor

- Gebruik moet **vrijwillig** zijn en per persoon uit te zetten.
- Leg het gebruik vast en bespreek het met de **ondernemingsraad**. Bij
  camerabeelden van werknemers geldt een instemmingsrecht als het om een
  personeelsvolgsysteem gaat. De opzet hierboven (lokaal, geen opslag, geen
  rapportage) maakt dit gesprek eenvoudig, maar vervangt het niet.
- Overweeg een korte DPIA. Deze pagina kan als technische onderbouwing dienen.
