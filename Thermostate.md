# Heizkörperthermostate
Es gibt mehrere Heizkörper-Thermostate ([Vergleichstabelle](https://homematic-ip.com/sites/default/files/downloads/vergleich-hmip-heizkoerperthermostate.pdf)):

## Classic-Thermostat
* spielt nur noch im Bestand eine Rolle, da es inkompatibel zu HmIP ist

## EVO-Thermostat
* vorgestellt 2021
* Bedienung durch Drehen des Thermostatkopfes
* kein **Flüstermodus**, soll aber besonders leise arbeiten

## Standard-Thermostat, erste Version
* Artikelbezeichnung HmIP-eTRV
* wurde durch das HmIP-eTRV-2 ersetzt und ist nicht mehr erhältlich
* aktuelle Revision ist nicht mehr mit der CCU2 kompatibel (blauer Karton), ab Ende 2022

## Standard-Thermostat, aktuelle Version
* Artikelbezeichnung [HmIP-eTRV-2](https://www.homematic-ip.com/produkte/detail/heizkoerperthermostat.html)
* vorgestellt 2017 (HmIP-eTRV 2015)
* Dreh-Drückrad
* **Flüstermodus**, daher besser geeignet für Schlafräume
* beleuchtetes Display
* **Metall-Überwurfmutter**
* auch als Bausatz verfügbar
* ~baugleich auch bei [wesmartify](https://www.wesmartify.de/marken/wesmartify) erhältlich~

## Basic-Thermostat
* Artikelbezeichnung  [HmIP-eTRV-B-2](https://www.homematic-ip.com/produkte/detail/homematic-ip-heizkoerperthermostat-basic.html)
* vorgestellt 2019
* Tasten zur Bedienung
* kein Flüstermodus
* Display ist **nicht beleuchtet**
* können ohne Basis betrieben werden: "Push to pair"; die Wochenprogramme werden dann direkt eingestellt
* ~baugleich (Display weicht ab) auch bei Lidl unter der Marke Silvercrest erhältlich~
* aktuelle Revision HmIP-eTRV-B-2 ist nicht mehr mit der CCU2 kompatibel, ab Ende 2022


## das Kompakte
* Artikelbezeichnung [HmIP-eTRV-C-2](https://www.homematic-ip.com/produkte/detail/homematic-ip-heizkoerperthermostat-kompakt.html)
* vorgestellt 2019, Upgrade zur Version 2 2021
* ohne Bedieneinheit
* die Version 2 hat eine verlängerte Batterielaufzeit von 5 Jahren (Version 1 ~3 Jahre)
* **Flüstermodus**, daher besser geeignet für Schlafräume

## Kompakt Plus
* Artikelbezeichnung [HmIP-eTRV-CL](https://homematic-ip.com/de/produkt/heizkoerperthermostat-kompakt-plus)
* vorgestellt 2023
* lange Batterielebensdauer von *7a*
* beleuchtetes Display
* wie das Basic-Thermostat ist ein Heizprofil am Gerät programmierbar
* Bediensperre mit PIN am Gerät


# Wandthermostate

## Das Basic-Thermostat
* Bezeichnung HmIP-WTH-B
* Tasten zur Bedienung
* Display ist **nicht beleuchtet**
* **kein 55'er Format** und damit nicht in Schalterserien integrierbar
* können ohne Basis betrieben werden: "Push to pair"; die Wochenprogramme werden dann direkt eingestellt
* nicht kompatibel mit dem Netzteil HmIP-BPS (oder HmIP-DS55)

## Das Standard-Thermostat
* HmIP-WTH-1
* Dreh-Drückrad zur Bedienung
* neue Revision seit Ende 2022

## Das Standard-Thermostat mit FBH-Funktion
* HmIP-WTH-2
* Dreh-Drückrad zur Bedienung

## Das Standard-Thermostat mit 220V-Schaltausgang
* HmIP-BWTH
* Dreh-Drückrad zur Bedienung

## Das Standard-Thermostat mit 24V-Schaltausgang
* HmIP-BWTH24
* Dreh-Drückrad zur Bedienung


# FAQ

> Benötigt man unbedingt einen **Fenstersensor**?

Nein. Die Thermostate haben selber noch eine **Temperatursturz-Erkennung** und schließen dann.
Nachteil ist, dass sie nach 30min wieder öffnen und die Erkennung etwas Zeit benötigt.

> Wie bekomme ich während einer längeren Abwesenheit mit, dass Batterien erschöpft sind?

**APP/CCU:** Es erfolgen Benachrichtigungen, wenn die **Spannung der Batterien niedrig** ist.

**APP:** Zusätzlich gibt es die "**Heizungsausfallwarnung**", welche eine Push-Mitteilung sendet, wenn die Solltemperatur innerhalb eines Zeitraums von 24h nicht erreicht wurde oder keine Statusinfo des Geräts eintrifft. Diese muss aktiviert werden.