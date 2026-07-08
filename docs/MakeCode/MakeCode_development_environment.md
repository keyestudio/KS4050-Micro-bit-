## 3.2.1 À propos de MakeCode

⚠️ **Les instructions suivantes s'appliquent au système Windows (dans le navigateur Google Chrome ou Microsoft Edge) mais peuvent également servir de référence si vous utilisez un autre système.**

**Programmation MakeCode :**

Ouvrez la version en ligne de MakeCode : [https://makecode.microbit.org/](https://makecode.microbit.org/)

MakeCode :

![Img](./media/A637.png)

Dans la zone d'édition de code, il y a toujours deux blocs, « **on start** » et « **forever** ». **Après la mise sous tension/réinitialisation, le code dans « on start » s'exécute une seule fois, tandis que celui dans « forever » s'exécute en boucle.**

Cliquez sur « **JS JavaScript** » pour afficher le langage JavaScript.

![Img](./media/A754.png)

Cliquez sur la flèche pour passer au langage « **Python** ».

![Img](./media/A814.png)

**Sélectionnez la langue de l'interface :**

![Img](./media/Animation-3.gif)

Étapes détaillées :

(1) Cliquez sur paramètres :

![Img](./media/A301.png)

(2) Cliquez sur « Langue » :

![Img](./media/A302.png)

(3) Sélectionnez une langue que vous connaissez. Ici nous la réglons sur « anglais ».

![Img](./media/A303.png)

## 3.2.2 Extensions MakeCode

### 3.2.2.1 Ajouter une extension

⚠️ **Nous fournissons les fichiers de code hexadécimaux (.hex) de chaque projet. Vous pouvez en importer directement un dans MakeCode ou construire les blocs de code manuellement. Pour cette dernière méthode, des bibliothèques doivent être ajoutées.**

⚠️ **<span style="color: rgb(255, 76, 65);">Remarque :</span>** Recherchez ce lien sur la page des extensions : `https://github.com/keyestudio/pxt-environment-kit-master`

![Img](./media/Animation-4.gif)

Étapes détaillées :

1\. Ouvrez MakeCode et cliquez sur ![Img](./media/A806.png) (paramètres) pour entrer dans « **Extensions** ».

![Img](./media/A842.png)

Ou cliquez sur « **Extensions** » au-dessus de **Advanced**.

![Img](./media/A900.png)

2\. Recherchez les mots-clés ou le lien GitHub de l'extension que vous souhaitez charger.

![Img](./media/A909.png)

3\. Ici, recherchez : `https://github.com/keyestudio/pxt-environment-kit-master`. Cliquez sur ![Img](./media/A3257.png) et vous verrez « **Environment-and-Science** »

![Img](./media/A306.png)

4\. Chargez-la.

![Img](./media/A3316.png)

5\. Chargée :

![Img](./media/A335.png)

### 3.2.2.2 Mettre à jour/Supprimer des extensions

⚠️ **Dans des circonstances normales, une fois les extensions ajoutées, il n'est pas nécessaire de les supprimer. La partie suivante sert uniquement à apprendre comment supprimer des extensions inutiles.**

![Img](./media/Animation-4.gif)

Étape détaillée :

1\. Cliquez sur « **JavaScript** » pour passer au code texte.

![Img](./media/A724.png)

2\. Cliquez sur « **Explorer** ».

![Img](./media/A749.png)

3\. Trouvez « **Environment-and-Science** » et cliquez sur ![Img](./media/A813.png) pour le supprimer.

![Img](./media/A824.png)

4\. « **Supprimer** ».

![Img](./media/A727.png)

## 3.2.3 Téléchargement du code MakeCode

### 3.2.3.1 Importer du code

Ici nous prenons le projet « **heartbeat** » comme exemple pour expliquer comment importer du code dans MakeCode.

![Img](./media/Animation-2.gif)

Étapes détaillées :

1\. Connectez la carte à l'ordinateur via le câble USB.

![Img](./media/A800.png)

Si la LED rouge à l'arrière de la carte est allumée, cela signifie que la carte est alimentée. Lorsque votre ordinateur communique avec la carte via le câble USB, la LED jaune clignote.

Ensuite la carte micro:bit apparaîtra sur votre ordinateur comme un lecteur nommé “MICROBIT”. Veuillez noter qu'il ne s'agit pas d'un disque USB ordinaire comme illustré ci‑dessous.

![Img](./media/A849.png)

2\. Ouvrez la version Web de MakeCode ou l'application Windows 10 pour programmer, et cliquez sur « **Import** ».

![Img](./media/A956.png)

3\. « **Import File...** »

![Img](./media/A042.png)

4\. « Choisir un fichier ».

![Img](./media/A06.png)

5\. Choisissez le fichier de code que vous voulez ouvrir. Ici nous choisissons « **heartbeat.hex** ».

![Img](./media/A28.png)

6\. « Allez-y √ » pour l'importer dans MakeCode.

![Img](./media/A149.png)

De plus, vous pouvez aussi glisser-déposer directement le fichier dans MakeCode.

![Img](./media/A202.png)

7\. Importé :

![Img](./media/A217.png)

### 3.2.3.2 Télécharger le code (WebUSB)

Si WebUSB de **Google Chrome**/**Microsoft Edge** est activé, vous pouvez accéder à votre périphérique matériel micro USB directement via la page web en ligne. Par conséquent, vous pouvez simplement cliquer sur « **Download** » pour télécharger le code sur la carte micro:bit.

![Img](./media/Animation.gif)

Étapes détaillées :

#### 3.2.3.2.1 Appairage des périphériques

1\. Connectez la carte à l'ordinateur via le câble USB.

![Img](./media/A951.png)

2\. Cliquez sur « **...** » et « **Connect device** ».

![Img](./media/A028.png)

3\. « **Next** ».

![Img](./media/A046.png)

4\. « **Pair** ».

![Img](./media/A104.png)

5\. Sélectionnez le « **device** » correspondant, puis « **Connect** ».

![Img](./media/A127.png)

6\. « **Done** ».

![Img](./media/A144.png)

#### 3.2.3.2.2 Télécharger le programme

Après la connexion, cliquez sur « **Download** » ![Img](./media/A212.png) et il changera en ![Img](./media/A220.png).

![Img](./media/A232.png)

⚠️ **ATTENTION :**

S'il n'y a aucun périphérique à choisir, veuillez vous référer au lien suivant pour le dépannage :

[https://makecode.microbit.org/device/usb/webusb/troubleshoot](https://makecode.microbit.org/device/usb/webusb/troubleshoot)

Si votre carte micro:bit doit mettre à jour son firmware, veuillez consulter :

[https://microbit.org/guide/firmware/](https://microbit.org/guide/firmware/)

### 3.2.3.3 Télécharger le code (non-WebUSB)

1\. Connectez la carte à l'ordinateur via le câble USB.

![Img](./media/A800.png)

Si la LED rouge à l'arrière de la carte est allumée, cela signifie que la carte est alimentée. Lorsque votre ordinateur communique avec la carte via le câble USB, la LED jaune clignote.

Ensuite la carte micro:bit apparaîtra sur votre ordinateur comme un lecteur nommé “MICROBIT”. Veuillez noter qu'il ne s'agit pas d'un disque USB ordinaire comme illustré ci‑dessous.

![Img](./media/A849.png)

2\. Si vous avez importé le code dans un autre navigateur, veuillez suivre :

![Img](./media/Animations-1.gif)

Étapes détaillées :

① Cliquez sur « **Download** » pour enregistrer un fichier « **.hex** » (un format lisible par micro:bit). Ensuite, copiez-collez-le sur le lecteur micro:bit.

Pour Windows, vous pouvez aussi le sélectionner puis choisir « Send to → MICROBIT » pour copier le fichier « **.hex** » sur le micro:bit. Pendant ce processus, l'indicateur jaune à l'arrière de la carte clignotera. Une fois terminé, la LED cesse de clignoter et reste allumée.

![Img](./media/A319.png)

![Img](./media/A449.png)

Ou glissez-déposez directement le fichier « **.hex** » dans MICROBIT.

![Img](./media/A341.png)

![Img](./media/A345.png)

② Après avoir téléchargé le code sur la carte micro:bit, la matrice LED 5×5 embarquée affiche ![Img](./media/A903.png) et ![Img](./media/A910.png) en boucle.

![Img](./media/A22.png)

⚠️ **Astuce 1 :** Pour le système Windows 10, vous pouvez également choisir l'application MakeCode Windows 10. Cliquez sur [Get Windows 10 App](https://apps.microsoft.com/detail/9nmqdq2xzkwk?hl=en-gb&gl=CN) pour programmer, puis cliquez simplement sur « **Download** » pour enregistrer le code sur la carte micro:bit.

⚠️ **Astuce 2 :** À chaque programmation, le disque MICROBIT s'ouvrira puis se fermera automatiquement, mais le fichier hexadécimal (**.hex**) que vous y avez copié ne sera pas affiché. La carte ne reçoit et n'exécute que le dernier fichier téléchargé (**.hex**) mais ne le stocke pas !