# ESP32 + DHT22 → MQTT (HiveMQ Cloud) → Node.js

Un ESP32 lit la **temperature** et l'**humidite** d'un capteur DHT22 et les publie en JSON
sur un broker **HiveMQ Cloud** (MQTT sur TLS). Un abonne **Node.js** recoit et affiche les mesures.
Le montage est simule avec **Wokwi** (aucun materiel necessaire).

Auteure : Salma HAMMI - Licence IDAI, FST Tanger.

## Architecture
```
DHT22 --> ESP32 --(MQTT, TLS 8883)--> HiveMQ Cloud --(MQTT)--> Node.js (subscriber.js)
```

## Materiel (simule sur Wokwi)
- ESP32 DevKit
- Capteur DHT22 : VCC → 3V3, GND → GND, SDA → GPIO 15

## Contenu
```
esp32/   sketch.ino, diagram.json, libraries.txt (a copier dans un projet Wokwi)
node/    subscriber.js, package.json, config.example.js
```

## Utilisation
1. Creer un cluster gratuit sur **HiveMQ Cloud** et un utilisateur (identifiant + mot de passe).
2. **ESP32 (Wokwi)** : creer un projet ESP32, coller `sketch.ino`, `diagram.json` et `libraries.txt`,
   remplacer `MQTT_SERVER`, `MQTT_USER`, `MQTT_PASSWORD`, puis lancer la simulation.
3. **Node.js** :
   ```
   cd node
   npm install
   copy config.example.js config.js     (puis remplir les identifiants)
   npm start
   ```
4. Les mesures s'affichent toutes les 5 secondes dans la console.

## Format du message (topic `idai/salma/capteur`)
```json
{"temperature": 24.5, "humidite": 61.0}
```

## Securite
Les identifiants ne sont **jamais** publies : `config.js` est dans `.gitignore`,
et `sketch.ino` contient des valeurs a remplacer.
