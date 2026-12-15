<div align="center">

<img src="docs/images/logo.png" alt="AssetCore-logo" width="112" height="112">

# AssetCore

### One platform. Complete IT visibility.

Professioneel IT-assetbeheer voor Windows: hardware, medewerkers, locaties, software, licenties,
onderhoud en netwerk op één plek, volledig op je eigen computer.

[![Nieuwste versie](https://img.shields.io/github/v/release/Jepper16/AssetCore-releases?label=nieuwste%20versie&color=4f8ef7&style=for-the-badge)](https://github.com/Jepper16/AssetCore-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Jepper16/AssetCore-releases/total?label=downloads&color=1b2a4a&style=for-the-badge)](https://github.com/Jepper16/AssetCore-releases/releases)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078d4?style=for-the-badge&logo=windows&logoColor=white)](#systeemeisen)

**[⬇️ Download AssetCore voor Windows](https://github.com/Jepper16/AssetCore-releases/releases/latest)**

</div>

---

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/dashboard-dark.png">
  <img src="docs/images/dashboard-light.png" alt="Het AssetCore-dashboard met KPI's en grafieken">
</picture>

## Wat is AssetCore?

AssetCore is een self-hosted platform voor IT-assetbeheer. Je registreert al je apparatuur, wie het
gebruikt, waar het staat, welke software en licenties erbij horen en wanneer het onderhoud nodig heeft. Het
is gebouwd voor meerdere organisaties met strikt gescheiden gegevens, en daarmee geschikt voor interne
ICT-afdelingen, kleine IT-bedrijven, Managed Service Providers en homelabs.

De Windows-app bevat alles wat nodig is: geen Docker, Python, Node.js of losse database. Installeren,
starten, gebruiken.

## Functies

| | |
|---|---|
| 🖥️ **Hardwarebeheer** | Apparatuur met automatische asset-tags, specificaties, foto's, documenten en geschiedenis. Zoeken, filteren, bulkbewerken en CSV-import en -export. |
| 👥 **Medewerkers en gebruikers** | Apparatuur uitgeven en innemen, uitgiftegeschiedenis per medewerker, inlogaccounts met rollen en rechten. |
| 📍 **Locaties** | Boomstructuur van vestigingen, gebouwen, verdiepingen, ruimtes, werkplekken en magazijnen. |
| 🔳 **QR-codes** | Een unieke QR-code per apparaat, labels afdrukken (ook in bulk op A4-vellen) en scannen met de camera. |
| 📦 **Software en licenties** | Licenties met plaatsen, vervaldatum en kosten; licentiesleutels versleuteld opgeslagen en elke inzage gelogd. |
| 🔧 **Onderhoud en reparaties** | Onderhoud, reparaties en storingen, terugkerende taken en onderhoudscontracten, met kosten per apparaat. |
| 🌐 **Netwerkbeheer** | Subnetten met adreskaart, IP-adressen, VLAN's, DNS-records, verbindingen en een netwerktopologie. |
| 📊 **Dashboard** | KPI's en grafieken die live uit de database komen, plus meldingen voor verlopende garanties en licenties. |
| 🏢 **Meerdere organisaties** | Volledig gescheiden klantomgevingen met een organisatiewisselaar en rollen per organisatie. |
| 📜 **Auditlog** | Onveranderbaar logboek van logins, wijzigingen en beheeracties, met filters en CSV-export. |
| 🔐 **Beveiliging** | Rollen met fijnmazige rechten, optionele tweestapsverificatie (MFA) en versleutelde gevoelige gegevens. |
| 🌗 **Licht en donker** | Moderne interface met lichte, donkere en systeemmodus en snel zoeken met <kbd>Ctrl</kbd>+<kbd>K</kbd>. |

<table>
  <tr>
    <td><img src="docs/images/hardware.png" alt="Overzicht van hardware"></td>
    <td><img src="docs/images/asset-detail.png" alt="Detailpagina van een apparaat"></td>
  </tr>
  <tr>
    <td align="center"><sub>Hardwareoverzicht</sub></td>
    <td align="center"><sub>Detailpagina van een apparaat</sub></td>
  </tr>
</table>

## Installeren

1. Ga naar de **[nieuwste release](https://github.com/Jepper16/AssetCore-releases/releases/latest)** en
   download `AssetCore-Setup-x.y.exe` onder *Assets*.
2. Start de installer. Beheerdersrechten zijn niet nodig: AssetCore wordt voor jouw Windows-account
   geïnstalleerd.
3. Waarschuwt Windows SmartScreen dat de uitgever onbekend is? De installer is (nog) niet met een
   code-signing-certificaat ondertekend. Kies **Meer informatie** en daarna **Toch uitvoeren**.
4. Bij de eerste start richt je AssetCore in: de naam van je organisatie, je eigen beheerdersaccount en
   optioneel **voorbeeldgegevens** om de app rustig te verkennen.

## Automatische updates

Een bestaande installatie houdt zichzelf up-to-date. Je hoeft hier niets opnieuw te downloaden.

- AssetCore zoekt bij het starten en daarna elke 6 uur naar een nieuwe versie en downloadt die op de
  achtergrond.
- Is de update binnen, dan kies je **Nu herstarten** of **Later**. Bij *Later* wordt hij geïnstalleerd zodra
  je AssetCore afsluit.
- Zelf controleren kan via **Help > Controleren op updates…**

## Je gegevens en back-ups

- Je gegevens staan lokaal in `%APPDATA%\AssetCore` en verlaten je computer niet. Ze blijven bewaard als je
  de app verwijdert.
- **Vóór elke update maakt AssetCore automatisch een back-up van de database.** De laatste 10 worden
  bewaard.
- Via het menu **Bestand** maak je zelf een volledige back-up (database, foto's en documenten) en zet je er
  een terug.
- Sla eenmalig je **herstelsleutel** op (*Bestand > Herstelsleutel opslaan…*) op een veilige plek. Die heb
  je nodig om een back-up op een andere computer of na een herinstallatie van Windows te gebruiken.

## Systeemeisen

| | |
|---|---|
| Besturingssysteem | Windows 10 of Windows 11, 64-bit (x64) |
| Rechten | Geen beheerdersrechten nodig |
| Download | Ongeveer 140 MB, plus ruimte voor je eigen gegevens |
| Internet | Alleen nodig voor het downloaden en voor updates |

De app is bereikbaar vanaf de computer waarop hij draait.

## Problemen oplossen

| Probleem | Oplossing |
|---|---|
| SmartScreen-waarschuwing bij installeren | Kies **Meer informatie** > **Toch uitvoeren** (zie *Installeren*). |
| "AssetCore kon niet starten" | Open de logbestanden in `%APPDATA%\AssetCore\logs` (of via **Bestand > Logbestanden openen**). |
| De app start twee keer | Er draait altijd maar één exemplaar; een tweede start brengt het bestaande venster naar voren. |

## Over deze repository

Deze repository bevat **alleen de Windows-installers** van AssetCore en is de bron voor de automatische
updates in de app. De broncode van AssetCore is privé. Elke release vermeldt in de release-notities wat er
in die versie is veranderd.

<div align="center">
<sub>AssetCore · One platform. Complete IT visibility.</sub>
</div>
