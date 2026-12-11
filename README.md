<!--
  Name     : README.md
  Purpose  : DroneRX overview — passive drone detection and identification (FR / EN)
  Author   : Eric PERRET
  Date     : 2026-12-11
  Version  : 3.8.0
  Code     : drone_rx_v3.ino V3.8 — drone_page.h V3.7
  License  : CC BY-NC 4.0 — commercial use forbidden without the author's written permission (eperret@azs.fr)
-->
# DroneRX — Passive Drone Detection & Identification

**M5Stack CoreS3 (ESP32-S3) — Autonomous passive RF scanner — firmware V3.8 / page V3.7**

DroneRX détecte et identifie les drones en temps réel par écoute passive des balises WiFi réglementaires, sans cloud ni dépendance externe.

DroneRX detects and identifies drones in real time by passively listening to regulatory WiFi beacons — no cloud, no external dependency.

<p align="center">
  <img src="page_ble_carte.jpg" alt="Page DroneRX — mode BLE, carte OpenStreetMap / DroneRX page — BLE mode, OpenStreetMap" width="300">
  &nbsp;&nbsp;
  <img src="page_wifi_sans_internet.jpg" alt="Page DroneRX — WiFi AP, sans Internet / DroneRX page — WiFi AP, no Internet" width="300">
</p>
<p align="center"><sub>
Gauche : mode BLE + données mobiles, carte OpenStreetMap, 2 drones FR (mode « Simu »).
Droite : page servie en WiFi AP, sans Internet — carte indisponible, liste des drones conservée.<br>
Left: BLE + mobile data, OpenStreetMap, 2 FR drones (« Simu » mode). Right: page served over WiFi AP, no Internet — no map, drone list still available.
</sub></p>

---

## Liaisons / Links

![Schéma des liaisons WiFi AP / BLE + données mobiles](liaisons.svg)

**FR —** Le boîtier a deux liaisons possibles avec le smartphone :

1. **WiFi AP `drone.local`** : le téléphone rejoint le WiFi du boîtier. Ce réseau n'a pas d'accès Internet, donc pas de fond de carte OpenStreetMap, ni de météo, ni d'ADS-B. Ce mode sert à charger la page puis à l'enregistrer sur le téléphone (bouton **Sauver**). Les données des drones passent par WebSocket (`ws://drone.local:81`).
2. **BLE + données mobiles** : on ouvre la page enregistrée sans être sur le WiFi du boîtier. La 4G/5G du téléphone charge Leaflet, les tuiles OpenStreetMap, Open-Meteo et AirLabs. Le Bluetooth LE (Web Bluetooth, Nordic UART) apporte les trames des drones. En retour, il envoie au boîtier la position et l'heure du téléphone, qui servent à horodater les balises émises.

**EN —** The box offers two links to the phone:

1. **WiFi AP `drone.local`**: the phone joins the box's WiFi. That network has no Internet access, so there are no OpenStreetMap tiles, no weather and no ADS-B. This mode is used to load the page and save it on the phone (**Sauver** button). Drone data flows over WebSocket (`ws://drone.local:81`).
2. **BLE + mobile data**: the saved page is opened off the box's WiFi. The phone's 4G/5G loads Leaflet, the OpenStreetMap tiles, Open-Meteo and AirLabs. Bluetooth LE (Web Bluetooth, Nordic UART) carries the drone frames. In return it sends the phone's position and time to the box, which uses them to timestamp the beacons it transmits.

> Web Bluetooth : Chrome / Edge sur Android et ordinateur. Non disponible sur Safari iOS.
> Web Bluetooth: Chrome / Edge on Android and desktop. Not available on iOS Safari.

---

## Fonctionnalités / Features

### Scanner RF passif / Passive RF Scanner
- **4 protocoles** : FR (SGDSN 6A:5C:35), ASTM F3411 ODID (FA:0B:BC), DJI DroneID (26:37:12), Parrot (90:3A:E6)
- **Décodeur DJI** conforme au format DroneID WiFi : lat/lon en radians×1e7, position Home, n° de série (sous-commande 0x11)
- **ODID** : type d'aéronef ASTM F3411 (0..15), altitude géométrique (barométrique en repli), vitesse verticale
- **Drones sans position** listés et affichés ; les champs manquants sont repris de la trame précédente
- **3 modes de scan** : Detection (canaux 1–14), Classic (1, 6, 11), Tracking (canaux actifs uniquement), dwell 1 s/canal
- **Waterfall SDR** temps réel sur l'écran — RSSI par canal avec code couleur par protocole
- **Beep mélodique** à chaque nouveau drone détecté

### Connectivité / Connectivity
- **WiFi Access Point** : SSID `drone.local`, captive portal, DHCP maison (hostname client), DNS (réponse NODATA hors A/IN), mDNS
- **BLE (Web Bluetooth)** : lien bidirectionnel via Nordic UART Service, notifications découpées à MTU-3, tampon 1024 o (aucun message tronqué)
- **Scan RF entre les bursts BLE** : pas de perte de détection
- **Zéro pairing** : connexion BLE directe, sans PIN, sans appairage

### Page HTML autonome / Standalone HTML Page
- Servie par l'ESP32 via le captive portal, sauvegardable localement pour usage hors-ligne
- **Carte Leaflet** (OpenStreetMap) avec position, trajectoire et altitude des drones
- **Prédiction de trajectoire** et alerte anticollision (seuil 200 m autour de l'opérateur)
- **Onglets Conn / Info / Météo / Drones** : détail par drone, météo temps réel et vent en altitude (Open-Meteo), avions ADS-B (AirLabs)
- **Tag « myself »** : marqueur position opérateur (GPS auto + placement manuel)
- **Mode Simu** : deux drones FR simulés, pour tester la page sans boîtier
- Position + heure du téléphone envoyées au boîtier toutes les 2 s

### Émission balise / Beacon TX
- Émission de balises **FR + ODID** simultanées sur canal 6
- Saisie de l'ID exploitant via **clavier tactile** ou depuis la page (**TX Config**)
- ID diffusé : partie publique seule (sans le suffixe secret « -xxx »)
- FR : route sur 2 octets (0–359°), hauteur / décollage ; ODID System et Location horodatés à l'heure du téléphone
- Stockage NVS persistant de l'ID

### Écran & interface / Display & UI
- Écran tactile avec navigation par états : Splash → Scan WiFi → Portal → Help → Mode Select → Sniff
- Écran portail : toucher = passer aux modes même sans client
- Affichage batterie, transport actif (BLE connecté / AP WiFi / BLE en attente), compteurs par protocole
- Veille automatique après 5 min d'inactivité BLE, réveil au toucher
- Boutons tactiles : Power Off, Reboot, Mode

---

## Architecture

```
M5Stack CoreS3
├── WiFi AP (drone.local)        → sert la page HTML + captive portal
│   ├── DHCP maison              → attribution IP + hostname client
│   ├── DNS catchall             → redirection captive portal
│   └── HTTP :80 / WebSocket :81 → page Leaflet + données temps réel
│
├── BLE (Nordic UART)            → trames drones vers navigateur (Web Bluetooth)
│   ├── ← position + heure tél.  → horodatage des balises TX
│   └── Scan RF entre bursts     → pas de perte de détection
│
├── Mode promiscuous             → écoute passive canaux WiFi
│   ├── Parsing OUI 4 protocoles → identification drone
│   └── Waterfall RSSI           → visualisation spectre en temps réel
│
└── Beacon TX (FR+ODID)          → émission balise identification
```

## Fichiers / Files

| Fichier | Rôle |
|---|---|
| `drone_rx_v3.ino` | Firmware V3.8 — scanner, AP, BLE, captive portal, waterfall, TX |
| `drone_page.h` | Page HTML/JS/CSS V3.7 embarquée (PROGMEM) — carte Leaflet, météo, ADS-B, Simu |
| `liaisons.svg` | Schéma des liaisons WiFi AP / BLE + données mobiles |
| `page_*.jpg` | Copies d'écran de la page (mode Simu) |
| `obd_can_bridge.ino`, `obd_build.sh` | Projet annexe : passerelle OBD/CAN (Seeed XIAO ESP32-S3 + MCP2515), indépendant de DroneRX |

## Matériel / Hardware

- **M5Stack CoreS3** (ESP32-S3, écran tactile 320×240, batterie, speaker)
- Aucun matériel additionnel requis

## Compilation

- **Core** : arduino-esp32 **3.x** (requis) — testé 3.3.12 + M5Unified 0.2.25
- **Board** : ESP32S3 Dev Module
- **USB CDC** : Enabled
- **PSRAM** : OPI
- **Flash** : 16MB QIO
- **Partition** : **16M Flash (3MB APP/9.9MB FATFS) — obligatoire** (binaire ~1,5 Mo > 1,2 Mo du schéma par défaut)
- **Librairies** : M5Unified, ESPmDNS, BLE (built-in Arduino ESP32)
- `drone_rx_v3.ino` et `drone_page.h` dans le même dossier de sketch

## Usage

1. Flasher le firmware sur le M5Stack CoreS3
2. L'appareil démarre sur l'écran splash — toucher pour continuer
3. Se connecter au WiFi `drone.local` (mot de passe : `drone.local`)
4. Le captive portal ouvre la page de détection
5. Enregistrer la page sur le téléphone (bouton **Sauver** ou menu du navigateur)
6. Quitter le WiFi du boîtier (données mobiles actives), ouvrir la page enregistrée, **BLE Connect** → carte OpenStreetMap + drones en direct
7. Choisir le mode de scan sur l'écran : Detection, Classic ou Tracking

---

**AH & EPERRET** — [eperret@azs.fr](mailto:eperret@azs.fr)

## Licence

**Usage libre non commercial** — [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.fr), avec mention obligatoire de la source et de l'auteur :

> DroneRX — Eric PERRET — https://github.com/ericperret/DroneRX

Toute utilisation commerciale est interdite sans autorisation écrite de l'auteur, à demander par courriel : **eperret@azs.fr**.
Conditions complètes (français / anglais) : [LICENSE](LICENSE).

## License (English)

**Free for non-commercial use** — [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/), with mandatory credit of the source and the author:

> DroneRX — Eric PERRET — https://github.com/ericperret/DroneRX

Any commercial use is forbidden without the author's written permission, requested by e-mail: **eperret@azs.fr**.
Full terms (French / English): [LICENSE](LICENSE).
