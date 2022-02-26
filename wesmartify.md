Die Auflistung basiert auf den Erfahrungen und müssen aktuell nicht mehr so sein. Vor allem was das Branding anbelangt, gibt es unterschiedliche Lieferungen (einmal ohne, einmal aufgedruckt oder auch als Aufkleber).

# passende Rahmenserien
Die Geräte haben eine weiße Farbe, die wesentlich heller ist, als die der Homematic IP-Geräte. Folgenden Schalterserien werden als passend empfunden:
* **Berker** S1 Polarweiß Matt
* **Gira** E2 / System 55 in reinweiß
* **Merten** M-Smart Aktivweiß (Achtung, hier *nicht* Polarweiß, das eher der Homematic IP Farbe entspricht)


# Geräte

## Dimmsteckdose "PDT 24001-XX"
* **kein** Logo aufgedruckt (weder "Homematic IP" noch "wesmartify")
* ließ sich offline mit **Eingabe von Key+SGTIN** problemlos an der RaspberryMatic (CCU) anlernen
* bedient sich wie alle anderen HmIP-Geräte auch
* meldet sich als HmIP-Gerät "HmIP-PDT" (und nicht wie aufgedruckt als "PDT 24001-XX")  
[[/images/Moehlenhoff_PDT_24001-XX.jpg|width=600px]]

## 6-fach-Taster
* Logo "wesmartify" auf dem Rahmen aufgeklebt
* ließ sich problemlos an der RaspberryMatic anlernen (v.3.61.5.20211113)
* bedient sich wie alle anderen HmIP-Geräte
* meldet sich als HmIP-Gerät "HmIP-WRC6"
<img src="https://abload.de/img/photo_2021-11-23_16-4n8jl7.jpg" width="500" height="300">
<img src="https://abload.de/img/photo_2021-11-23_16-40okk8.jpg" width="600" height="300">

# 2-fach-Taster
* lässt sich nicht in der CCU/RaspberryMatic updaten (1.4.2 -> 1.10.0)
  * [RedMatic-Issue 761](https://github.com/jens-maus/RaspberryMatic/issues/761)
  * [HM-Forum: WRC2 1.10.0 Firmware wird nicht erkannt](https://homematic-forum.de/forum/viewtopic.php?f=65&t=58953)  
* **kein** Branding (Danke an @Flow4IT)
* meldet sich als "HMIP-WRC2"
  * Benamungs-Inkonsistenz "großes 'M'" kommt von Homematic IP und gilt auch für den Original WRC2
[[/images/Moehlenhoff_HmIP-WRC2.jpg|width=600px]]

# UP-Dimmaktor

* lässt sich in der RaspberryMatic der CCU3 problemlos anlernen wie der herkömmliche HMIP FDT auch. Wird auch entsprechend in der Übersicht der Geräte gelistet. 

# 8-Kanal-Fernbedienung
* gibt **mehrere Varianten**, mit und ohne Branding (Danke an @Rübe und @DT80LC2)
* meldet sich als "HmIP-RC8"  
[[/images/Moehlenhoff_HmIP-RC8.jpg|width=600px]]

# Dimmaktor für Markenschalter
* 
* "HmIP-BDT"   
[[/images/Moehlenhoff_BDT_24001.jpg|width=600px]]

# Schaltsteckdose
* **aufgedrucktes** Branding
* meldet sich als "HmIP-PS" (Danke an @Flow4IT)  
[[/images/Moehlenhoff_HmIP_PS.jpg|width=600px]]

# Schalt-Mess-Steckdose "PSM 21001-XX"
* kein Branding / Branding, leicht rückstandslos entfernbar
* meldet sicht als "HmIP-PSM" (Danke an @TI_)
* Bilder wie beim Dimmer
* FW Version 2.6.2

# Präsenzmelder
* mit Branding
* Meldet sich als "HmIP-SPI" (Danke @Loopo)
* FW Version 1.2.4, Update problemlos    
[[/images/Moehlenhoff_SPI.jpg|width=600px]]

# Temperatur- und Luftfeuchtigkeitssensor "STH 61001-XX"
* Branding auf dem Rahmen (Danke @seluce)
* Meldet sich als "HmIP-STH"   
[[/images/Moehlenhoff_STH_61001-XX.jpg|width=600px]]

# Fensterkontakt für Rahmenintegration

# Fenster-/Türkontakt optisch
* Kein Branding
* Meldet sich als "HmIP-SWDO"

# Fenstergriffsensor "SRH 63001-XX"
* Kein Branding
* Meldet sich als "HmIP-SRH" (Danke @Loopo und @seluce)
* FW Version 1.0.1, Update auf 1.2.10 war **erfolgreich**   
[[/images/Moehlenhoff_SRH_61001-XX.jpg|width=600px]]

# Schlüsselbundfernbedienung
gibt wohl 2 Versionen
* HmIP-KRCH
> * Kein Branding
> * Meldet sich als "HmIP-KRCH" (Raspberrymatic 3.59.6.20211009)
> * FW Version 1.4.1, Update auf 1.10.0 war erfolgreich
* HmIP-KRCA
> * Branding auf der Fernbedienung (kann man nicht entfernen)
> * Meldet sich als "HmIP-KRCA" (CCU3 3.61.7)
> * Firmware update auf 1.10.0 funktioniert

# Bewegungsmelder außen
* kein Branding vorhanden
* Meldet sich als "HmIP-SMO-A" an CCU3
* Firmwareupdate auf 1.2.8 funktioniert

# Bewegungsmelder innen
* Meldet sich als "HmIP-SMI"
* Update auf 1.4.8 (mit der RaspberryMatic) erfolgreich

# Alarmsirene innen
* Meldet sich als "HmIP-ASIR"
* Update auf 1.4.2 (mit CCU3) erfolgreich