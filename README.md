# Simulateur Web compatible Ordi Baby (Préservation éducative)

Un simulateur autonome en HTML5 / JavaScript permettant de redonner vie aux **26 activités éducatives** du jouet **Ordi Baby** (Nathan) sur ordinateur, tablette et smartphone, directement depuis un navigateur web moderne, **sans installation ni connexion internet**.

> **[Testez la démonstration en ligne (avec grilles vierges)](https://pulsar33.github.io/ordibaby-web/ordibaby.html)**  
> *Découvrez l'interface, les consignes vocales et le xylophone directement dans votre navigateur sans rien télécharger.*

> **Avertissement légal & Propriété intellectuelle**  
> Ce projet est une initiative indépendante, gratuite et non commerciale réalisée dans un but de préservation numérique et d'usage éducatif privé.  
> **« Ordi Baby »** et **« Nathan »** sont des marques déposées appartenant à leurs propriétaires respectifs. **« Simon »** est une marque déposée appartenant à Hasbro. Ce dépôt n'est ni affilié, ni approuvé, ni sponsorisé par les éditions Nathan ni par Hasbro.  
> **Aucune illustration originale n'est fournie dans ce dépôt** afin de respecter les droits d'auteur des illustrateurs et de l'éditeur. Seules des grilles vierges de substitution sont incluses.

---

## Fonctionnalités

* **100 % autonome (hors-ligne) :** Fonctionne directement par double-clic sur le fichier HTML (protocole file://), sur PC (Chromium/Chrome/Edge), tablette et smartphone (Firefox Android).
* **26 activités complètes :**
  * **Mode Découverte :** Exploration libre des images, mots, chiffres, lettres, heures et notes de musique.
  * **Mode Jeu :** Logique des moitiés, associations visuelles, tri masculin/féminin, vrai/faux, prévention des dangers, puzzles, suites logiques, syllabes, lecture de l'heure, comptines guidées au xylophone, jeu de mémoire inspiré de Simon (qui n'existait pas dans le produit original), calcul, alphabet et orthographe.
* **Synthèse vocale & Xylophone métallophone :** Consignes vocales en français (Web Speech API) et synthèse audio WAV native sans latence.
* **Ergonomie tactile :** Mode plein écran et ajustement horizontal par pincement à deux doigts sur écrans tactiles.

---

## Installation et utilisation

### 1. Récupérer le projet

Téléchargez l'ensemble des fichiers de ce dépôt dans un même dossier sur votre appareil :

* **ordibaby.html** (version utilisateur pour l'enfant)
* **ordibaby_dev.html** (version ajustable pour programmeur)
* **donnees_ordibaby.js** (contenant le paramétrage des 50 zones tactiles pour chacune des 26 fiches)
* **Fiche00.png** à **Fiche26.png** (27 grilles vierges prêtes à l'emploi)

### 2. Remplacer les grilles vierges par vos propres fiches

Le dépôt est livré avec 27 grilles vierges (**Fiche00.png** à **Fiche26.png**, format 1890 × 940 pixels, matrice de 10 colonnes sur 5 lignes) permettant de tester immédiatement le simulateur. Pour afficher les illustrations de votre jouet :

1. Numérisez les **27 planches** (la table des jeux + les 26 fiches) de votre jouet personnel.
2. Rognez chaque numérisation pour ne conserver que la matrice de 10 colonnes sur 5 lignes.
3. Enregistrez vos images au format PNG dans le dossier du projet en **remplaçant les fichiers vierges correspondants** :
   * **Fiche00.png** : Table des jeux / sommaire
   * **Fiche01.png** à **Fiche26.png** : Les 26 fiches d'activités

*(À défaut de posséder les planches d'origine, vous pouvez également dessiner vos propres illustrations sur ces grilles vierges en vous aidant du mode Découverte de l'application.)*

### 3. Lancer le simulateur

Ouvrez simplement **ordibaby.html** dans votre navigateur web (PC, tablette ou smartphone). Le fichier **donnees_ordibaby.js** et les images **FicheXX.png** sont chargés automatiquement.

---

### 4. Dépannage : prononciation anglophone sur Android (Samsung)

Sur Android, le navigateur utilise le moteur de synthèse vocale (*Text-to-Speech*) configuré par défaut sur l'appareil. Sur certains smartphones (notamment **Samsung**), le moteur installé par défaut peut prononcer certaines syllabes courtes à l'anglaise (par exemple *« Hi »* sur la Fiche 15).

Pour retrouver une prononciation française optimale :
1. Ouvrez les **Paramètres** de votre appareil Android.
2. Recherchez **Synthèse vocale** (ou accédez à *Gestion globale → Langues et saisie → Synthèse vocale*).
3. Appuyez sur **Moteur préféré** et sélectionnez **Reconnaissance et synthèse vocale de Google** (*Services vocaux de Google*) à la place du moteur Samsung.
4. Vérifiez que la langue est réglée sur **Français (France)**, puis relancez votre navigateur.

## Licence du code source

Le code source original de ce simulateur (HTML, CSS et JavaScript) est mis à disposition librement à des fins éducatives et personnelles sous licence MIT.
