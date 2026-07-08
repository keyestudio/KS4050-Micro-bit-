## Fehlerbehebung

Code lässt sich nicht auf Micro:bit herunterladen und das Laufwerk MAINTENANCE erscheint.

#### 1. Problem

In letzter Zeit berichten viele Nutzer, dass das Micro:bit-Board beim Herunterladen von Code nicht reagiert.

Wenn Ihre Vorgehensweise korrekt ist, haben Sie möglicherweise versehentlich die Reset-Taste gedrückt und sind so in den Wartungsmodus gelangt, oder die Firmware wurde durch eine Fehlbedienung gelöscht.

Wenn Sie das Micro:bit-Board anschließen, erscheint das Laufwerk “**MAINTENANCE**”, was bedeutet, dass das Programm nicht heruntergeladen werden kann. 

MAINTENANCE wird wie folgt angezeigt:

![Img](./media/158.png)

#### 2. Lösung

(1). Laden Sie die **<span style="color: rgb(255, 76, 65);">.hex</span>-Datei** von dieser Seite auf Ihren Computer herunter.

Download the latest micro:bit firmware-0255: [https://www.microbit.org/get-started/user-guide/firmware/](https://www.microbit.org/get-started/user-guide/firmware/)

**<span style="color: rgb(255, 76, 65);">Hinweis:</span>** Wenn Sie nicht von dieser Website herunterladen möchten, stellen wir sie auch in unserem Tutorial zur Verfügung.

(2). Nachdem die neueste Firmware (Firmware for V2.20_V2.21.hex) heruntergeladen wurde, ziehen Sie diese in das “<span style="color: rgb(255, 76, 65);">MAINTENANCE</span>”-Laufwerk, um das Micro:bit wieder in den Normalmodus zu versetzen. <span style="color: rgb(255, 76, 65);">Bitte wählen Sie je nach Modell des Micro:bit-Boards eine andere Firmware aus. Hier wird Firmware for V2.20_V2.21 als Beispiel verwendet.</span>

![Img](./media/326.png)

![Img](./media/331.png)

#### 3. Vermeiden, in “MAINTENANCE” zu gelangen

(1) Stellen Sie sicher, dass die Reset-Taste beim Anschließen des Boards mit dem USB-Kabel **nicht** gedrückt wird. Viele Anfänger drücken beim Einstecken des USB-Kabels versehentlich die Reset-Taste, wodurch der Firmware-Flashing-Modus aktiviert wird (**<span style="color: rgb(255, 76, 65);">ein häufiger Fehler von Anfängern</span>**).

![Img](./media/228.png)

(2) Ziehen Sie das Kabel während des Herunterladens nicht plötzlich ab, da sonst die Firmware verloren gehen kann und das micro:bit in den “MAINTENANCE”-Modus wechselt.

(3) Falsche Verkabelung im Experiment kann ebenfalls einen Kurzschluss oder einen Firmware-Verlust verursachen.

#### 4. Herunterladen mit WebUSB

Probleme beim Koppeln des Micro: bit mit WebUSB (/ device/usb/webusb)?

**Schritt 1: Kabel überprüfen**

Stellen Sie sicher, dass Ihr micro:bit mit einem Micro-USB-Kabel an Ihren Computer angeschlossen ist. Sie sollten in Windows Explorer ein Laufwerk MICROBIT sehen, wenn es verbunden ist.

![Img](./media/321.png)

Wenn Sie das MICROBIT sehen, fahren Sie bitte mit Schritt 2 fort. 

Wenn nicht:

- Prüfen Sie, ob das USB-Kabel funktioniert. Funktioniert das Kabel an einem anderen Computer? Falls nicht, verwenden Sie ein anderes Kabel. Einige Kabel liefern möglicherweise nur Strom und übertragen keine Daten.
- Versuchen Sie einen anderen USB-Anschluss an Ihrem Computer. 
- Ist das Kabel in Ordnung, aber Sie können das MICROBIT-Laufwerk immer noch nicht sehen? Dann könnte ein Problem mit Ihrem micro:bit vorliegen. Versuchen Sie die zusätzlichen Schritte in der [Fehlerbehebung](https://support.microbit.org/support/solutions/articles/19000024000-fault-finding-with-a-micro-bit) auf microbit.org.
- Wenn dies nicht hilft, können Sie ein [Support-Ticket](https://support.microbit.org/support/tickets/new) erstellen, um die Micro:bit Foundation über das Problem zu informieren. Falls Sie das tun, überspringen Sie den Rest dieser Schritte.

**Schritt 2: Firmware-Version prüfen**

Möglicherweise muss die Firmware-Version auf dem micro:bit aktualisiert werden. Lassen Sie uns das prüfen:

① Öffnen Sie das MICROBIT-Laufwerk.

![Img](./media/A8491.png)

② Öffnen Sie die Datei DETAILS.TXT.

![Img](./media/0452.png)

③ Suchen Sie in der Datei nach Informationen zu den Schnittstellenversionen und zum Bootloader.

![Img](./media/501.png)

Wenn die Version 0234, 0241 oder 0243 ist, müssen Sie die Firmware Ihres micro:bit aktualisieren. Gehen Sie zu Schritt 3 und befolgen Sie die Upgrade-Anweisungen.

Wenn die Version 0249, 0257 oder höher ist, haben Sie die richtige Firmware; fahren Sie einfach mit Schritt 4 fort.

**Schritt 3: Firmware aktualisieren**

① Trennen Sie das USB-Kabel und die externe Stromversorgung vom micro:bit-Board.

② Schließen Sie das USB-Kabel wieder an, nachdem Sie die Reset-Taste gedrückt und gehalten haben. Sobald Sie das Kabel einstecken, können Sie die Reset-Taste loslassen. Sie sollten nun das Laufwerk MAINTENANCE (anstelle von MICROBIT) sehen. Außerdem bleibt eine gelbe LED-Anzeige eingeschaltet. 

![Img](./media/551.png)

![Img](./media/AAC1.webp)

③. Laden Sie die Firmware-.hex-Datei herunter: [https://microbit.org/guide/firmware/](https://microbit.org/guide/firmware/). <span style="color: rgb(255, 76, 65);">Bitte wählen Sie je nach Modell des Micro:bit-Boards eine andere Firmware aus. Hier wird Firmware for V2.20_V2.21 als Beispiel verwendet.</span>

![Img](./media/0629.png)

④ Ziehen Sie die <span style="color: rgb(255, 76, 65);">.hex</span>-Datei in das **MAINTENANCE**-Laufwerk.

![Img](./media/331.png)

⑤ Die gelbe LED blinkt, während die <span style="color: rgb(255, 76, 65);">.hex</span>-Datei kopiert wird. Danach erlischt die LED und das micro:bit startet neu. Das Laufwerk MAINTENANCE ändert sich nun zu MICROBIT.

⑥ Das Upgrade ist abgeschlossen! Sie können die Datei <span style="color: rgb(255, 76, 65);">DETAILS.TXT</span> öffnen, um die Firmware-Version zu überprüfen, die mit der der kopierten .hex-Datei übereinstimmt.

Wenn Sie mehr über das Anschließen des Boards, den MAINTENANCE-Modus und das Aktualisieren der Firmware erfahren möchten, lesen Sie bitte die [Firmware-Anleitung](https://microbit.org/guide/firmware/).

**Schritt 4: Browser-Version prüfen**

WebUSB kann erfordern, dass Sie Ihren Browser aktualisieren. Prüfen Sie, ob Ihr Browser zu einer der folgenden Plattformen passt: Android, Chrome OS, Linux, macOS oder Windows 10 (Chrome 65+).

**Schritt 5: Gerät koppeln**

Nachdem Sie die Firmware aktualisiert haben, öffnen Sie den Chrome-Browser, gehen Sie zum Editor und klicken Sie in den Einstellungen auf Pair Device. 

Siehe [WebUSB](https://microbit.org/get-started/user-guide/web-usb/) (/ device / usb / webusb) für Anweisungen zum Koppeln.