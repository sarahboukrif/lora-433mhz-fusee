# 📡 Système de télécommunication LoRa 433 MHz pour prototype de fusée

> Mini-projet du **BTEC — Bright Technical Engineering Club**, École Nationale Supérieure des Technologies Avancées (ENSTA).
> Thème : antennes et RF.

## 🎯 Contexte et objectif

Ce projet est le **système de télécommunication d'un prototype de fusée**.
Le but est de **transmettre des messages par radio entre une station au sol et la fusée**, au moyen d'une liaison **LoRa à 433 MHz**, sans Wi-Fi, sans Bluetooth et sans réseau mobile.

Le projet a été réparti entre deux groupes :
- **la fusée** (structure et prototype) a été fabriquée par un autre groupe du club ;
- **notre équipe** a réalisé toute la partie **transmission et communication** : choix du module radio, câblage, alimentation, firmware, antenne et tests de la liaison.

## ⚙️ Ce que fait le système

Chaque extrémité de la liaison est un nœud **ESP32 + module LoRa RA-01**, l'un côté station au sol et l'autre côté fusée.
Un message court est envoyé par radio. Le nœud récepteur l'affiche avec la **puissance reçue (RSSI)** et le **rapport signal/bruit (SNR)**, ce qui permet de juger la qualité du lien.

La liaison a d'abord été validée au banc, entre deux ordinateurs portables. Le projet sert aussi à **caractériser la liaison RF** : diagramme de rayonnement, polarisation, gain, VSWR, facteur d'étalement et temps d'occupation du canal (airtime).

---

## 🧭 Architecture

```
        STATION AU SOL                                     PROTOTYPE DE FUSÉE
 PC ──USB── ESP32 ──SPI── RA-01 ── antenne  ~~~ 433 MHz ~~~  antenne ── RA-01 ──SPI── ESP32
                                                                              (alimenté par batterie)
```

Pour les essais au banc, chaque ESP32 est branché à un PC : le PC A envoie le message et le PC B le reçoit.

| Élément | Rôle |
|---|---|
| PC portable | Saisie du message et lecture du résultat dans le Moniteur série |
| ESP32 | Microcontrôleur qui pilote le module LoRa et communique avec le PC |
| Module RA-01 | Émetteur-récepteur LoRa 433 MHz basé sur le SX1278 |
| Antenne ressort | Antenne hélicoïdale compacte 433 MHz (émission et réception) |
| Alimentation 3,3 V + condensateurs | Alimentation propre pour éviter les resets du module |

Deux nœuds identiques sont construits : un **émetteur (TX)** et un **récepteur (RX)**. Le nœud embarqué dans la fusée est alimenté par batterie LiPo et un convertisseur buck.

> 💡 La structure de la fusée, surtout si elle est en plastique ou en métal, peut modifier l'accord et le diagramme de l'antenne ressort. La liaison doit donc être vérifiée avec l'antenne installée dans la fusée.

---

## 🔧 Matériel

| Composant | Qté | Remarque |
|---|---|---|
| ESP32 DevKit (ESP32-WROOM-32) | 2 | Modèle « classique » supposé |
| Module LoRa RA-01 (SX1278, 433 MHz) | 2 | Vérifier le brochage |
| Antenne ressort 433 MHz | 2 | Une par module, bien fixée |
| Batterie LiPo 3S (11,1 V) | 1–2 | Optionnelle, pour un nœud autonome (pack protégé) |
| Convertisseur buck 5 V (≥ 1 A, 2 A conseillé) | 2 | Régler sur 5,0 V **avant** de brancher l'ESP32 |
| Régulateur 3,3 V | optionnel | Si le module redémarre sur le 3V3 de l'ESP32 |
| Condensateur céramique 100 nF | 2 | Au plus près des broches d'alimentation |
| Condensateur 10–47 µF | 2 | Découplage ; respecter la polarité |
| Breadboard, fils, câbles USB **data** | — | — |

**Caractéristiques du RA-01 :** 410–525 MHz (ici 433 MHz), alimentation 2,5–3,7 V (3,3 V typique), 18 ± 1 dBm max, ≈ 93 mA en émission et ≈ 12 mA en réception, interface SPI, half-duplex.

> ⚠️ **Ne jamais alimenter le RA-01 en 5 V.** Ne jamais émettre sans antenne branchée.

---

## 🔌 Câblage ESP32 ↔ RA-01

| RA-01 | ESP32 | Fonction |
|---|---|---|
| 3.3V / VCC | Rail 3,3 V | Alimentation (pas 5 V) |
| GND | GND | Masse commune |
| SCK | GPIO18 | Horloge SPI |
| MISO | GPIO19 | Données module → ESP32 |
| MOSI | GPIO23 | Données ESP32 → module |
| NSS / CS | GPIO5 | Chip select SPI |
| RST | GPIO14 | Reset du module |
| DIO0 | GPIO26 | Interruption TX/RX |
| DIO1 / DIO2 | — | Non utilisés |

Sur un ESP32-S3 ou C3, les broches SPI peuvent être différentes : adapter le code. Sur l'ESP32 classique, éviter les GPIO6 à GPIO11, réservés à la mémoire flash.

---

## 💻 Logiciel

**Prérequis**
- Arduino IDE 2.x
- Paquet de cartes **esp32** (Espressif Systems)
- Bibliothèque **LoRa** de Sandeep Mistry
- Moniteur série réglé sur **115200 bauds**, fin de ligne **Newline**

**Paramètres radio (identiques des deux côtés)**

| Paramètre | Valeur |
|---|---|
| Fréquence | 433 MHz |
| Bande passante | 125 kHz |
| Facteur d'étalement (SF) | 8 |
| Coding rate | 4/5 |
| Préambule | 8 symboles |
| Sync word | `0x12` |
| CRC / en-tête | CRC activé, en-tête explicite |
| Puissance TX | 10 dBm au départ |

**Organisation du dépôt (suggestion)**

```
├── transmitter/transmitter.ino   # Nœud émetteur (PC A)
├── receiver/receiver.ino         # Nœud récepteur (PC B)
├── docs/433MHz_LoRa_guide.pdf    # Guide technique complet
└── README.md
```

---

## 🚀 Mise en route

1. Câbler les deux nœuds et vérifier **3,3 V** sur le VCC du module au multimètre.
2. Téléverser `transmitter.ino` sur l'ESP32 A et `receiver.ino` sur l'ESP32 B.
3. Alimenter d'abord le récepteur, puis l'émetteur. Antennes verticales et parallèles, à 1–2 m l'une de l'autre.
4. Dans le Moniteur série du PC A, taper `Hello BTEC` puis Entrée.
5. Le PC B doit afficher :

```
Received: Hello BTEC | RSSI=-45 dBm, SNR=9.75 dB
```

*(les valeurs de RSSI et SNR ci-dessus sont un exemple ; elles dépendent de la distance et de l'environnement)*

---

## 📶 Antenne ressort

| Grandeur | Valeur |
|---|---|
| Longueur d'onde λ à 433 MHz | ≈ 0,692 m |
| λ/4 | ≈ 173 mm |
| Hauteur du ressort | ≈ 28 mm |
| Nombre de spires | 31 |
| Diamètre moyen | ≈ 4,5 mm |

C'est une **hélice en mode normal** (pas en mode axial) : le rayonnement est **maximal perpendiculairement à l'axe du ressort** et minimal le long de l'axe. Un ressort vertical rayonne donc surtout vers l'horizon.
Le diagramme présenté dans le guide est une **simulation AN-SOF** (gain crête ≈ 4,8 dBi sur plan de masse parfait, ≈ 1,8 dBi en espace libre). Ce n'est pas une mesure de l'antenne installée.

---

## 🧪 Plan de test

| Étape | Expérience | À relever |
|---|---|---|
| 1 | Antennes verticales, 1–2 m, 20 messages | Messages reçus, RSSI, SNR |
| 2 | Distance portée à 10 m puis 50 m | Messages reçus, RSSI, SNR |
| 3 | Rotation d'une antenne de 90° à 1–2 m | Effet de la polarisation |
| 4 | Essais en SF7, SF8, SF9 (si autorisé) | Airtime, messages reçus |

**Compromis LoRa :** un SF plus élevé améliore la sensibilité et la portée, mais allonge le temps d'antenne. Une bande passante plus large augmente le débit mais réduit la sensibilité.

---

## 🛠️ Dépannage

| Problème | À vérifier |
|---|---|
| `LoRa init failed` | 3,3 V sur le module, masse commune, broches SPI, RST, DIO0, polarité des condensateurs |
| Aucun paquet reçu | Mêmes fréquence, SF, BW, CR et sync word ; antennes branchées ; récepteur lancé |
| RSSI faible | Orientation des antennes, distance, métal à proximité, puissance TX |
| Texte illisible | Débit série, longueur du message, paramètres LoRa différents |

---

## ⚖️ Note réglementaire

Le module peut se régler sur toute la plage 410–525 MHz, mais cela **n'autorise pas** à émettre sur n'importe quelle fréquence. Avant les essais, vérifiez les règles locales pour la bande 433 MHz : canal, puissance et rapport cyclique (duty cycle). Les messages sont limités à 200 caractères, et le code n'émet jamais en continu.

---

*BTEC — ENSTA · Build • Explain • Measure*
