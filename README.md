# CubeSat 3U — Prototypage & Dimensionnement (IDM-CIC / IDM-View)

Prototypage numérique et dimensionnement d'un **CubeSat 3U d'observation optique** en orbite héliosynchrone (**SSO 550 km**), réalisé dans le cadre du cours **SP518 (Prototypage Satellite)** avec la suite **IDM-CIC / IDM-View** (standard CNES / ESA d'ingénierie concourante).

---

## Objectif de la mission
- **Orbite :** Héliosynchrone (SSO), altitude **550 km**, période **95,65 min** (60 min Soleil / 35,65 min éclipse).
- **Charge utile :** Caméra optique **1024 × 1024 px** (8 bits/px), cadence 1 image/min sur **10 min/orbite** (en phase éclairée).
- **Liaison sol :** 2 passages/jour au-dessus de la France (8 min utiles chacun, efficacité 80 %).
- **Contraintes mécaniques :** Enveloppe P-POD **100 × 100 × 340,5 mm**, masse maximale **6,00 kg**.

---

## Chiffres clés & Bilans système

| Domaine | Paramètre | Exigence | Résultat obtenu | Statut |
| :--- | :--- | :--- | :--- | :---: |
| **Masse** | Masse totale (5 % COTS / 20 % estimés) | ≤ 6,00 kg | **2,767 kg** *(2,458 kg sans marge)* | OK |
| **Centrage (CdG)** | X / Y / Z (par rapport au centre) | ±2 cm / ±2 cm / ±7 cm | **≈ 0,0 / 0,37 / 0,17 cm** | OK |
| **Inerties** | Rangé et déployé | Compatible ADCS | **Ixx/Iyy ≈ 0,022 · Izz ≈ 0,004 kg·m²** | OK |
| **Stockage bord** | Autonomie 48 h (comp. ×5) | ≥ 63,14 Mo | **4 Go** (`ISIS iOBC`, 2×2 Go SD) | OK |
| **Débit radio** | Liaison Bande S | ≥ 0,33 Mbit/s | **4,3 Mbit/s** (`ISIS TXS`, marge > ×13) | OK |
| **Batterie** | Capacité min. (DoD nom. 20 %, +20 %) | ≥ 29,04 Wh | **38,5 Wh** (`GOMspace BP4` Li-ion, 2S2P) | OK |
| **Panneaux solaires** | Puissance requise au Soleil | ≥ 15,91 W | **16,74 W EOL** (4 faces 300×82 mm) | OK |

---

## Architecture matérielle retenue
- **Structure :** Châssis 3U standard (`Structure_3U`, 0,50 kg, 100 × 100 × 300 mm).
- **EPS (Énergie) :** `ISISPACE 3U Solar Panels` (2 faces fixes + 2 ailes déployables, 300 × 82 × 3 mm), batterie `GOMspace NanoPower BP4` (Li-ion 2S2P, 6,0–8,4 V, 38,5 Wh avec chauffage intégré), `PCDU_01`.
- **OBC / C&DH :** `ISIS On Board Computer (iOBC)` (ARM9 400 MHz, 4 Go SD).
- **ADCS :** `CubeSpace CubeADCS` (pointage 3-axes < 0,5°, roues à réaction + magnétocoupleurs).
- **TTC (Comms) :** Émetteur Bande S `ISIS TXS` (33 dBm, jusqu'à 4,3 Mbit/s) + `Telemetry_01` + `Antenna_01`.
- **Charge utile :** `Camera_01` (pointage nadir `-Z`, champ de vue dégagé).

---

## États d'assemblage (IDM-View)

| État 1 — Intégration interne | État 2 — Satellite fermé | État 3 — Configuration déployée |
| :---: | :---: | :---: |
| ![État 1](Views/Etat_1_3D.png) | ![État 2](Views/Etat_2_3D.png) | ![État 3](Views/Etat_3_3D.png) |
| Structure semi-transparente & pile électronique interne (OBC, ADCS, PCDU, BP4, TTC, caméra) | Enveloppe 3U fermée (sans panneaux solaires déployables), antenne déployée sur `+Z` | 4 faces solaires actives déployées symétriquement sans obstruction |

> Une vidéo de revue 3D (`IdmView_Etats.mp4`) ainsi que les vues 2D/3D et le fichier `legende.txt` sont disponibles dans le dossier [`Views/`](Views/).

---

## Conclusions & Limites de la mission
- **Faisabilité confirmée :** L'architecture retenue respecte l'ensemble des exigences mécaniques, électriques, de stockage et de transmission radio pour un profil d'observation de **10 min/orbite**.
- **Facteur dimensionnant (énergie) :** La puissance disponible avec 4 faces solaires actives de 300 × 82 mm (**16,74 W EOL**) constitue le principal facteur limitant. Au-delà d'environ **22,2 min d'observation par orbite**, le bilan énergétique orbital devient déficitaire.
- **Marges de masse et évolution :** La masse totale (**2,767 kg** avec marges 5 % COTS / 20 % estimés) laisse une marge confortable de plus de **3,2 kg** sous la limite lanceur de 6,00 kg. En phase préliminaire, ce budget équipements n'inclut pas encore le harnais électrique, la visserie/entretoises ni le blindage thermique, qui s'intègrent facilement dans cette limite.
- **Intégration mécanique, thermique & accès :** Les déploiements de l'antenne (`+Z`) et des ailes solaires (`±X`) sont orthogonaux et sans interférence avec le champ de vue nadir de la caméra (`-Z`). Le maintien de la batterie Li-ion au-dessus de 0 °C en charge est assuré par le chauffage intégré à la `BP4`. Les accès satellite fermé (JTAG, UART debug, RBF, charge batterie) sont regroupés sur une face latérale (trappe / découpe d'accès).
- **Points de vigilance (interfaces électriques) :** Deux réserves restent identifiées sur l'émetteur `ISIS_TXS` (carte fille LVDS requise + tension d'alimentation mini `7 V` alors que la `BP4` peut descendre à `6,0 V`, imposant de limiter la DoD ou d'ajouter un élévateur de tension).

---

## Contenu du dépôt
```text
├── README.md
├── SP518_ALAUX_PERRET-BARDOU_Final.idm     # Modèle 3D & base de données IDM-CIC / IDM-View
├── SP518_ALAUX_PERRET-BARDOU_Bilans.xlsx   # Bilans de masse, puissance, stockage, débit, centrage & interfaces
└── Views/
    ├── Etat_1_2D.png / Etat_1_3D.png
    ├── Etat_2_2D.png / Etat_2_3D.png
    ├── Etat_3_2D.png / Etat_3_3D.png
    ├── IdmView_Etats.mp4
    └── legende.txt
