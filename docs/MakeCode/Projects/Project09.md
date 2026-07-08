### 3.3.9 Plateforme de surveillance OLED multi-capteurs Micro:bit

#### 3.3.9.1 Aperçu

![Img](./media/top1.png)

Dans ce projet, nous utilisons la carte micro:bit comme unité de traitement centrale pour lire les valeurs de ses capteurs intégrés (y compris le capteur de lumière, le capteur de température, le microphone) ainsi que des capteurs externes (comme le capteur de poussière PM2.5, le capteur de pluie et le capteur ultraviolet solaire), puis ces valeurs seront affichées en temps réel sur l'OLED via l'interface I2C.

En même temps, la rotation du ventilateur sur le module moteur 130 peut être contrôlée en appuyant sur le bouton A de la carte Micro:bit, et la pulvérisation de brume d'eau depuis le module d'atomisation peut être contrôlée en appuyant sur le bouton B de la carte Micro:bit.

![Img](./media/bottom1.png)

#### 3.3.9.2 Composants requis

| ![Img](./media/microbitV2.png)| ![Img](./media/ExpansionBoard.png) |![Img](./media/OLED.png)|
| :--: | :--: | :--: |
| micro:bit V2 board ×1 | carte d'extension micro:bit ×1 | afficheur OLED ×1 |
|![Img](./media/PM2.5-1.png) |![Img](./media/motor.png)|![Img](./media/steam1.png)|
| capteur de poussière PM2.5 ×1 | moteur ×1 | capteur de pluie ×1 |
|![Img](./media/UV-sensor1.png)|![Img](./media/batterycase.png)| ![Img](./media/AAbattery.png)|
| capteur ultraviolet ×1| porte-piles ×1| pile AA(**auto-fournies**) ×6|
|![Img](./media/usb.png) |![Img](./media/4pin.png)|![Img](./media/3pin.png)|
| câble micro USB ×1| fil 4 broches ×3 | fil 3 broches ×3 |
|![Img](./media/Atomization1.png) | ![Img](./media/fan.png) |  | 
| module d'atomisation ×1| ventilateur ×1|  |

#### 3.3.9.3 Schéma de câblage

⚠️ **Lors du câblage, veuillez faire attention à la couleur des fils.**

|capteur ultraviolet| couleur du fil | broche du shield micro:bit | broche de la carte micro:bit |
| :--: | :--: | :--: | :--: |
| G | black | G | G |
| V | red | V2 | V |
| S | yellow | 0 | P0 |

|capteur de pluie| couleur du fil | broche du shield micro:bit | broche de la carte micro:bit |
| :--: | :--: | :--: | :--: |
| G | black | G | G |
| V | red | V1 | V |
| S | yellow | 1 | P1 |

| capteur de poussière PM2.5 | couleur du fil | broche du shield micro:bit | broche de la carte micro:bit |
| :--: | :--: | :--: | :--: |
| GND | black | G | G |
| VCC | red | V2 | V |
| LED | blue | 9 | P9 |
| OUT | green | 2 | P2 |

| module d'atomisation | couleur du fil | broche du shield micro:bit | broche de la carte micro:bit |
| :--: | :--: | :--: | :--: |
| G | black | G | G |
| V | red | V2 | V |
| S | yellow | 16 | P16 |

| moteur | couleur du fil | broche du shield micro:bit | broche de la carte micro:bit |
| :--: | :--: | :--: | :--: |
|  G  | black | G | G |
|  V  | red | V2 | V |
| IN+ | blue | 13 | P13 |
| IN- | green | 15 | P15 |

| afficheur OLED | couleur du fil | broche du shield micro:bit | broche de la carte micro:bit |
| :--: | :--: | :--: | :--: |
| GND | black | G | G |
| VCC | red | V2 | V |
| SDA | blue | 20 | P20 |
| SCL | green | 19 | P19 |

![Img](./media/couj11.png)

#### 3.3.9.4 Flux du code

![Img](./media/flow-chart-11.png)

#### 3.3.9.5 Code de test

**Code complet:**

![Img](./media/couj011.png)

![Img](./media/line1.png)

**Brève explication:**

① Initialiser les pixels de l'OLED, effacer l'OLED. La matrice LED 5×5 affiche ![Img](./media/ab3.png). Définir les valeurs initiales des variables Total_Sound, Sample_Num, Threshold_Value, Final_Volume, UV, Rain, Temperature, Light、Sound, et pm2.5_dust à 0.

![Img](./media/cou42.png)

② L'intensité du son après filtrage.

![Img](./media/cou43-1.png)

③ Lecture des valeurs d'intensité lumineuse, du volume sonore, de la température, de l'ultraviolet, de l'intensité de pluie et de la concentration de poussières PM2.5.

![Img](./media/cou43.png)

④ Instruction conditionnelle : if()...else...

Appuyez sur le bouton A de la carte micro:bit, et le moteur fera fonctionner le ventilateur. Sinon, le ventilateur ne tournera pas.

![Img](./media/cou44.png)

⑤ Instruction conditionnelle : if()...else...

Appuyez sur le bouton B de la carte micro:bit, et le module d'atomisation pulvérisera de la brume d'eau. Sinon, il ne fonctionnera pas.

![Img](./media/cou440.png)

⑥ Afficher les valeurs d'ultraviolet, de température, d'intensité de pluie, d'intensité lumineuse, de volume sonore et de concentration de poussières PM2.5 sur l'OLED.

![Img](./media/cou45.png)

#### 3.3.9.6 Résultat du test

![Img](./media/4top.png)

Après avoir câblé et alimenté via le câble micro USB, connectez l'alimentation externe (6 piles AA) pour garantir une alimentation suffisante.

Pour l'application Windows 10, cliquez simplement sur download. Pour le navigateur, envoyez le fichier “.hex” à la carte micro:bit.

Après avoir téléversé le code de test sur la carte micro:bit, elle lit les valeurs de ses capteurs intégrés (y compris le capteur de lumière, le capteur de température, le microphone) ainsi que des capteurs externes (comme le capteur de poussière PM2.5, le capteur de pluie et le capteur ultraviolet solaire), puis peut afficher l'intensité lumineuse, la température, l'intensité sonore, l'intensité de précipitation, l'intensité des ultraviolets solaires et la concentration de poussières PM2.5 en temps réel et de manière intuitive via l'écran OLED avec interface I2C.

Soufflez de l'air (ou faites un bruit très fort) dans le microphone sur la carte Micro:bit (⚠️ **<span style="color: rgb(255, 76, 65);">rappel spécial : souffler de l'air a un effet plus prononcé</span>**), et l'affichage OLED montrera l'intensité du souffle d'air (ou du bruit).

Lorsque le bouton A de la carte micro:bit est pressé, le ventilateur du module moteur tourne. Lorsque le bouton B de la carte est pressé, le module d'atomisation pulvérise de la brume d'eau.

⚠️ <span style="color: rgb(255, 76, 65);">**Rappel spécial :**</span> Parfois, la tension d'alimentation externe peut être insuffisante. Dans ce cas, il peut être nécessaire d'appuyer deux fois sur le bouton de la carte micro:bit avant que le ventilateur commence à tourner ou que le module de brumisation commence à pulvériser.

![Img](./media/dongtu-9.gif)

⚠️ <span style="color: rgb(255, 76, 65);">**Note spéciale : Si les données affichées sur l'écran OLED subissent des gelures intermittentes, c'est parce que plusieurs modules de capteurs fonctionnent ensemble, entraînant une insuffisance de tension et de courant. Veuillez appuyer sur le bouton reset au dos de la carte mère Micro:bit.**</span>

⚠️ **Note : Les blocs de construction utilisés dans l'expérience ne sont pas inclus dans ce kit.**

<span style="color: rgb(0, 209, 0);">(**Astuce :** Si aucun résultat n'est observé, veuillez appuyer sur le bouton reset de la carte micro:bit.)</span>

![Img](./media/4bottom.png)