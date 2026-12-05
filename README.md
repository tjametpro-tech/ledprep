# LEDPrep

Préparation d'écrans LED (murs, câblage data et électrique, accroche, mire, synoptiques, dossier PDF A3).
Hors ligne, Windows 10/11 (Edge ou Chrome).

## Installer (première fois)

1. Télécharge **[LEDPrep-v10.1.zip](https://github.com/tjametpro-tech/ledprep/raw/versions/LEDPrep-v10.1.zip)**.
2. Clic droit sur le zip > **Extraire tout…** (ne lance pas l'appli depuis l'intérieur du zip).
3. Double-clic sur **LEDPrep.exe**. Si Windows affiche « Windows a protégé votre PC » :
   *Informations complémentaires* > *Exécuter quand même*.

Le guide complet est dans `LISEZ-MOI.txt` (dans le zip).

## Mises à jour

Rien à faire : LEDPrep vérifie au lancement s'il existe une version plus récente et propose
**« Mettre à jour »** (bandeau orange). Les projets sont conservés.

## Version actuelle : 10.1

- Points à traiter cliquables : un clic mène au mur, à la dalle, au port, à l'appareil ou à la liaison concernés.
- Contrôleurs NovaStar : capacités relevées sur les fiches techniques officielles, avec la version et le lien
  de chaque fiche (Configuration > Contrôleurs) ; ports de secours exclus du total.
- Capacité d'un port selon le contrôleur, la fréquence, les 10 ou 12 bits et la carte de réception ;
  largeur et hauteur max de sortie contrôlées.

## Version 10.0

- Projets enregistrés en fichiers dans Documents\LEDPrep (un fichier par projet), avec sauvegardes, corbeille et Ctrl+Z.
  Au premier lancement, les projets des versions précédentes y sont recopiés.
- Calculs électriques : facteur de puissance 0,95, protections remplies à 80 % au plus, dalles max par ligne,
  contrôle de chaque circuit contre sa prise, kVA et neutre estimé. Capacité des ports selon la fréquence et les bits.
- Accroche : poids des dalles + 10 % pour le câblage et les accessoires.
- Sécurité : LEDPrep.exe n'obéit plus qu'à sa propre fenêtre ; mises à jour signées et vérifiées,
  retour à l'ancienne version si la nouvelle ne démarre pas.
- PDF plus lisible (textes renvoyés à la ligne, une mire par contrôleur), thème sombre par défaut.

## Version 9.8

- Message de confirmation après une mise à jour.

## Version 9.7

- Mises à jour automatiques par internet, avec contrôle d'intégrité.
- Lanceur Windows plus robuste (port occupé, navigateur absent, fenêtre réduite).
- Corrections : plantages, longueurs décimales (12,5 m), alertes de phase, logos plus légers.

---
Fichiers lus par la mise à jour automatique : `LEDPrep-version.txt` (version, empreinte sha256, nouveautés, signature), `LEDPrep.exe`, `LEDPrep.html`.
