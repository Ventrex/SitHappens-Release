# Beheer (IT)

## Installatie

`SitHappens-Setup-x.y.z.exe` vraagt om beheerdersrechten, omdat het de Windows
Firewall-regels aanmaakt. Stil installeren:

```bat
SitHappens-Setup-0.2.0.exe /VERYSILENT /SUPPRESSMSGBOXES /NORESTART /TASKS="autostart"
```

- `/TASKS="autostart"`: SitHappens start bij het inloggen voor alle gebruikers
  (HKLM Run). Laat het weg als gebruikers dat zelf mogen kiezen. In de app
  staat ook *Starten met Windows* (per gebruiker, HKCU Run).
- Er draait altijd maar één exemplaar per gebruiker.
- De-installeren verwijdert de app en de firewall-regels. Gebruikersgegevens in
  `%APPDATA%\SitHappens` blijven staan.

## Instellingen per gebruiker, standaardwaarden en vastzetten

Iedere Windows-gebruiker heeft eigen instellingen en een eigen afstelling.
Gebruikers worden onderscheiden door hun Windows-account, nooit door hun gezicht.

Volgorde (later wint):

1. ingebouwde standaardwaarden
2. **standaardwaarden van IT:** `C:\ProgramData\SitHappens\defaults.json` of registry `HKLM\SOFTWARE\Policies\SitHappens\Defaults`
3. de eigen keuzes van de gebruiker
4. **vastgezet door IT:** `C:\ProgramData\SitHappens\policy.json` (onder `"locked"`) of registry `HKLM\SOFTWARE\Policies\SitHappens`

Vastgezette instellingen zijn in het instellingenscherm grijs, met de tekst
*"(ingesteld door je IT-afdeling)"*. 

### Beschikbare instellingen

| Naam | Standaard | Betekenis |
|---|---|---|
| `language` | `auto` | `auto`, `nl`, `en` (of een andere taal uit `locales/`) |
| `sensitivity` | `normal` | `low`, `normal`, `high` |
| `bad_posture_seconds` | `45` | hoe lang een houdingsprobleem moet duren voor een melding |
| `second_screen_minutes` | `3` | hoe lang opzij kijken voor een melding |
| `second_screen_angle` | `20` | graden hoofddraaiing die als "opzij" telt (als het tweede scherm niet is afgesteld) |
| `check_break` | `true` | pauzeherinnering ("je zit te lang") aan of uit |
| `break_minutes` | `75` | pauzeherinnering na zoveel minuten zitten |
| `suggest_exercises` | `true` | bij de pauzeherinnering een oefening voorstellen |
| `check_stand` | `false` | zit-sta-bureau: herinnering om te gaan staan (alleen aanzetten waar zulke bureaus zijn) |
| `stand_minutes` | `45` | herinnering om te staan na zoveel minuten zitten |
| `check_eyes` | `false` | oogpauze 20-20-20 |
| `eyes_minutes` | `20` | oogpauze elke zoveel minuten |
| `check_water` | `false` | herinnering om water te drinken |
| `water_minutes` | `60` | water-herinnering elke zoveel minuten |
| `repeat_minutes` | `10` | minimale tijd tussen twee dezelfde meldingen |
| `check_forward_head`, `check_slouch`, `check_lean`, `check_too_close`, `check_second_screen`, `check_shoulders`, `check_hand_on_face` | `true` | controles aan of uit |
| `check_head_tilt` | `true` | hoofd lang scheef houden |
| `notifications` | `true` | popups over houding en herinneringen tonen |
| `sound` | `true` | zacht geluidje bij een melding |
| `phone_pause` | `true` | geen houdingsmeldingen zolang iemand op de telefoon kijkt |
| `check_phone` | `true` | zachte tip als iemand lang op de telefoon kijkt |
| `phone_minutes` | `5` | telefoon-tip na zoveel minuten |
| `gentle_first` | `true` | eerst wordt het icoon oranje (en eventueel de schermrand), de popup komt later |
| `gentle_seconds` | `30` | zoveel seconden na de zachte waarschuwing komt de popup |
| `edge_glow` | `true` | zachte oranje rand om het scherm bij een waarschuwing |
| `confirm_restored` | `false` | "Goed zo"-melding als de houding na een melding weer goed is |
| `quiet_during_calls` | `true` | geen popups tijdens Teams/Zoom-gesprekken, daarna één samenvatting |
| `workplace_tips` | `true` | werkplek-tips tonen na het afstellen |
| `show_score` | `true` | houdingsscore (0–100) tonen |
| `theme` | `system` | `system`, `light`, `dark` |
| `notification_style` | `window` | `window` (eigen venstertje, aanbevolen; werkt ook als Windows *Niet storen* aan staat) of `windows` (Windows-melding) |
| `quiet_when_presenting` | `true` | geen meldingen bij presenteren, volledig scherm of Niet storen |
| `camera_index` | `0` | welke camera (0 = eerste) |
| `camera_mode` | `auto` | `auto`, `shared` (altijd delen), `release` (altijd loslaten bij gesprekken) |
| `release_when_mic_in_use` | `true` | camera loslaten zodra een andere app de microfoon gebruikt (gesprek begint) |
| `fps` | `2` | beelden per seconde (meer = nauwkeuriger, meer processorgebruik) |
| `autostart` | `true` | starten met Windows (per gebruiker) |
| `allow_updates` | `true` | gebruikers mogen zelf een gedownloade update installeren (via het dashboard) |
| `update_url` | GitHub Releases | downloadpagina die het dashboard in de browser opent; leeg = geen knop (bijvoorbeeld een intranetpagina) |
| `hotkey_pause` | `ctrl+alt+shift+p` | sneltoets pauzeren/hervatten |

Registry-waarden mogen als tekst (REG_SZ) of als getal (REG_DWORD) worden gezet.

## Camera en Teams

SitHappens kan de camera tijdens gesprekken vrijgeven of delen. Voor kantoorlaptops met Windows 11 is het
aan te raden om "meerdere apps tegelijk" voor de camera aan te zetten, als de
camera dat ondersteunt, en `camera_mode` op `shared` te zetten. Dan meet de app ook
tijdens vergaderingen.

## Netwerk

De app heeft geen netwerkverbinding nodig, ook niet voor updates of licenties.
Een uitgaande regel *"SitHappens - geen internet (uit)"* blokkeert al het verkeer.
Dat kan ook centraal via Intune of Groepsbeleid met een programmaregel op
`C:\Program Files\SitHappens\SitHappens.exe`.

## Processorgebruik

Standaard 2 beelden per seconde. Op een gangbare laptop is dat een paar procent
processorgebruik. Tijdens het afstellen tijdelijk meer, voor het live beeld.

## Bijwerken naar een nieuwe versie

Draai de nieuwe installer over de oude heen, ook als SitHappens bij gebruikers open staat:

```
SitHappens-Setup-0.3.2.exe /VERYSILENT /SUPPRESSMSGBOXES /NORESTART
```

- De installer sluit SitHappens netjes af in alle sessies, zodat de statistieken van
  vandaag bewaard blijven. Lukt dat niet binnen 5 seconden, dan wordt de app gestopt.
- Instellingen, afstelling en statistieken (in `%APPDATA%\SitHappens`) blijven staan.
  Je vorige keuzes (map, autostart voor alle gebruikers) worden overgenomen.
- Bij een stille update door een gebruiker of beheerder start de app daarna opnieuw.
  Bij uitrol als SYSTEM (bijvoorbeeld Intune) gebeurt dat niet: dan start de app weer
  bij de volgende aanmelding.
- SitHappens zoekt zelf nooit online naar updates. Wil je niet dat gebruikers zelf
  updaten, vergrendel dan `allow_updates` op `false`.

## Herstellen en verwijderen

- De installer bewaart een kopie van zichzelf in `C:\Program Files\SitHappens\setup\`.
  Daarmee werken *Wijzigen* in Windows Instellingen → Apps, *SitHappens herstellen* in het
  Startmenu en **Herstellen** in het dashboard. Stil herstellen:
  `"C:\Program Files\SitHappens\setup\SitHappens-Setup.exe" /repair /VERYSILENT /SUPPRESSMSGBOXES /NORESTART`
- Stil verwijderen: `"C:\Program Files\SitHappens\unins000.exe" /VERYSILENT /SUPPRESSMSGBOXES /NORESTART`.
  De firewallregels en de autostart worden verwijderd. Gebruikersgegevens in
  `%APPDATA%\SitHappens` blijven bij stil verwijderen altijd staan; alleen bij een
  gewone verwijdering vraagt SitHappens de gebruiker of die ook weg mogen.
- Staat `allow_updates` vergrendeld op `false`, dan toont het dashboard geen knoppen voor
  bijwerken, herstellen en verwijderen.

