# 🔥 Thermomètre haute température DIY (poêle à bois)

Thermomètre connecté pour poêle à bois, insert ou cheminée.
Il mesure la température avec un thermocouple type K, l'affiche sur un petit écran et la remonte dans Home Assistant.

![Photo du montage](photos/???.jpg)

## Matériel

| Composant | Détail |
|---|---|
| Microcontrôleur | ESP32 DevKit 30 broches (USB-C) |
| Convertisseur | Module MAX6675 |
| Sonde | Thermocouple type K |
| Écran | ??? (26 × 11 mm) |
| Boîtier | Imprimé en 3D (fichiers dans `stl/`) |
| Fixation | Colliers rilsan |

## Câblage

| MAX6675 | ESP32 |
|---|---|
| VCC | 3V3 |
| GND | GND |
| SCK | GPIO ??? |
| CS | GPIO ??? |
| SO | GPIO ??? |

| Écran | ESP32 |
|---|---|
| VCC | 3V3 |
| GND | GND |
| SDA | GPIO ??? |
| SCL | GPIO ??? |

## Boîtier imprimé en 3D

- Fichiers dans le dossier `stl/`
- Fond plat avec oreilles pour colliers rilsan
- Ouverture USB-C et passage pour la sonde
- L'écran se clipse dans le couvercle
- Réglages conseillés : PETG ou ASA, 0,2 mm, ??? % de remplissage

⚠️ Le boîtier doit être fixé dans une zone **froide** du poêle : seule la sonde thermocouple va au contact de la chaleur.

## Installation du programme

1. Ouvrir `firmware/???` dans ESPHome (ou l'IDE Arduino)
2. Renseigner son Wi-Fi et ses identifiants
3. Flasher l'ESP32 en USB
4. Le capteur apparaît automatiquement dans Home Assistant

## Licence

MIT — libre de le reprendre et de le modifier.
