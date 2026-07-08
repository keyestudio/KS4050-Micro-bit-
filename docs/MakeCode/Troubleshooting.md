## Probleemoplossing

Code kan niet naar de Micro:bit worden gedownload en de MAINTENANCE-schijf verschijnt.

#### 1. Probleem

Onlangs ondervinden veel gebruikers dat de Micro:bit niet reageert wanneer ze code proberen te downloaden.

Als je de handelingen correct uitvoert, heb je mogelijk per ongeluk de resetknop ingedrukt en ben je in de MAINTENANCE-modus terechtgekomen, of is de firmware verloren geraakt door een verkeerde handeling.

Sluit de Micro:bit aan; de “**MAINTENANCE**” schijf verschijnt, wat betekent dat het programma niet kan worden gedownload. 

MAINTENANCE wordt als volgt weergegeven:

![Img](./media/158.png)

#### 2. Oplossing

(1). Download het **<span style="color: rgb(255, 76, 65);">.hex</span> bestand** van deze pagina naar je computer.

Download de nieuwste micro:bit firmware-0255: [https://www.microbit.org/get-started/user-guide/firmware/](https://www.microbit.org/get-started/user-guide/firmware/)

**<span style="color: rgb(255, 76, 65);">Opmerking:</span>** Als je niet van deze website wilt downloaden, bieden we het ook aan in onze handleiding.

(2). Nadat de nieuwste firmware(Firmware for V2.20_V2.21.hex) is gedownload, sleep je deze naar de “<span style="color: rgb(255, 76, 65);">MAINTENANCE</span>” om de Micro:bit terug te zetten in de normale modus. <span style="color: rgb(255, 76, 65);">Selecteer de juiste firmware afhankelijk van het model van de Micro:bit. Hier is Firmware for V2.20_V2.21 als voorbeeld gebruikt.</span>

![Img](./media/326.png)

![Img](./media/331.png)

#### 3. Voorkom dat je in “MAINTENANCE” komt

(1) Zorg ervoor dat de resetknop **niet** wordt ingedrukt bij het aansluiten van de kaart met de USB-kabel. Veel beginners drukken per ongeluk op de resetknop bij het aansluiten van de USB-kabel, waardoor de firmware-flashmodus wordt ingeschakeld (**<span style="color: rgb(255, 76, 65);">een veelgemaakte fout door beginners</span>**).

![Img](./media/228.png)

(2) Koppel de kabel niet plotseling los tijdens het downloaden van het programma; anders kan de firmware verloren raken en gaat de micro:bit in de “MAINTENANCE” modus.

(3) Foute bedrading tijdens het experiment kan ook kortsluiting veroorzaken of verlies van firmware tot gevolg hebben.

#### 4. Downloaden met WebUSB

Problemen met het koppelen van de Micro:bit met WebUSB (/ device/usb/webusb)?

**Stap 1: Controleer de kabel**

Zorg ervoor dat je micro:bit met een micro USB-kabel op je computer is aangesloten. Je zou een MICROBIT-schijf in Windows Verkenner moeten zien zodra het is aangesloten.

![Img](./media/321.png)

Als je de MICROBIT ziet, ga dan naar stap 2. 

Als je deze niet ziet:

- Zorg dat de USB-kabel werkt. Werkt de kabel op een andere computer? Zo niet, gebruik dan een andere kabel. Sommige kabels leveren alleen stroom en kunnen geen gegevens overdragen.
- Probeer een andere USB-poort op je computer.
- Is de kabel goed maar zie je nog steeds de MICROBIT-schijf niet? Hm, dan kan er een probleem met je micro:bit zijn. Probeer de extra stappen die beschreven staan in de [probleemoplossing](https://support.microbit.org/support/solutions/articles/19000024000-fault-finding-with-a-micro-bit) op microbit.org.
- Als dit niet helpt, kun je een [support ticket](https://support.microbit.org/support/tickets/new) indienen om de Micro:bit Foundation over het probleem te informeren. Als je dat doet, sla de rest van deze stappen over.

**Stap 2: Controleer de firmwareversie**

Het is mogelijk dat de firmwareversie op de micro:bit een update nodig heeft. Laten we het controleren:

① Ga naar het MICROBIT-station.

![Img](./media/A8491.png)

② Open het DETAILS.TXT-bestand.

![Img](./media/0452.png)

③ Zoek in het bestand naar relevante informatie over interfaceversies en de bootloader.

![Img](./media/501.png)

Als de versie 0234, 0241 of 0243 is, moet je de firmware op je micro:bit bijwerken. Ga naar stap 3 en volg de upgrade-instructies.

Als de versie 0249, 0257 of hoger is, heb je de juiste firmware; ga door naar stap 4.

**Stap 3: Firmware bijwerken**

① Koppel de USB-kabel en de externe voeding los van de micro:bit.

② Sluit de USB-kabel opnieuw aan terwijl je de resetknop ingedrukt houdt. Zodra je de kabel aansluit, kun je de resetknop loslaten. Je zou nu MAINTENANCE (in plaats van de MICROBIT) moeten zien. Ook blijft een gele LED-indicator branden. 

![Img](./media/551.png)

![Img](./media/AAC1.webp)

③. Download het firmware .hex-bestand: [https://microbit.org/guide/firmware/](https://microbit.org/guide/firmware/). <span style="color: rgb(255, 76, 65);">Selecteer de juiste firmware afhankelijk van het model van de Micro:bit. Hier is Firmware for V2.20_V2.21 als voorbeeld gebruikt.</span>

![Img](./media/0629.png)

④ Sleep het <span style="color: rgb(255, 76, 65);">.hex</span>-bestand naar de **MAINTENANCE**-schijf.

![Img](./media/331.png)

⑤ De gele LED knippert terwijl het <span style="color: rgb(255, 76, 65);">.hex</span>-bestand wordt gekopieerd. Daarna gaat de LED uit en wordt de micro:bit opnieuw gestart. De MAINTENANCE-schijf verandert nu weer in MICROBIT.

⑥ De upgrade is voltooid! Je kunt het <span style="color: rgb(255, 76, 65);">DETAILS.TXT</span>-bestand openen om de firmwareversie te controleren die overeenkomt met die van het .hex-bestand dat je hebt gekopieerd.

Als je meer wilt weten over het aansluiten van de kaart, de MAINTENANCE-modus en het upgraden van de firmware, raadpleeg dan de [firmwaregids](https://microbit.org/guide/firmware/).

**Stap 4: Controleer de versie van de browser**

WebUSB kan vereisen dat je je browser bijwerkt. Controleer of je browserversie overeenkomt met een van de volgende: Android, Chrome OS, Linux, macOS en Windows 10 Chrome 65+.

**Stap 5: Pair device**

Zodra je de firmware hebt bijgewerkt, open je de Chrome-browser, ga je naar de editor en klik je in de instellingen op Pair Device. 

Zie [WebUSB](https://microbit.org/get-started/user-guide/web-usb/) (/ device / usb / webusb) voor instructies voor het koppelen.