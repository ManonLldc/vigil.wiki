# Objectif du projet
* Créer un réseau local d’ESP32 capable de s’envoyer des messages sur une longue distance.
* Gérer des rôles ou permissions pour contrôler qui peut faire quoi.
* Stocker les messages localement.
### Choix de la technologie
L’ESP32 est un microcontrôleur compact, puissant et connecté, parfait pour tous les projets nécessitant à la fois
calcul et communication sans fil. C’est un peu comme un petit ordinateur programmable ultra-polyvalent, mais
dédié à des tâches électroniques embarquées.
* Communication : Wi-Fi Mesh (painlessMesh)
* Permet de relayer les messages entre plusieurs ESP32.
* Étend la portée totale du réseau au-delà de ce qu’un seul ESP32 pourrait faire.
* Stockage des données :
* Local sur chaque ESP32 avec SPIFFS/LittleFS.
### Organisation possible du réseau
* Les messages passent de nœud en nœud via le Mesh pour atteindre tous les ESP32.
* L’ESP32 maître vérifie les permissions et conserve un historique si nécessaire.
### Étapes pour commencer
* Commencer par un petit réseau Mesh : 2–3 ESP32 qui s’envoient des messages.
* Ajouter le stockage local : chaque ESP32 peut sauvegarder les messages reçus.
* Introduire les rôles : définir admin/utilisateur et contrôler les actions selon le rôle.
* Étendre le réseau : ajouter plus d’ESP32 et vérifier que le Mesh relaie correctement les messages.


## ESP-MESH avec ESP32/ESP8266 – Résumé
Doc → https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/index.html
ESP-MESH est un protocole réseau basé sur le Wi-Fi permettant à plusieurs dispositifs (nœuds)
de communiquer entre eux sous un même réseau local sans point d'accès central. Chaque
nœud relaie les transmissions des autres, assurant une couverture étendue et une autoorganisation du réseau. Si un nœud est retiré, le réseau se réorganise pour maintenir la communication.
La bibliothèque painlessMesh simplifie la création de réseaux maillés avec les cartes ESP32 et
ESP8266. Elle permet une mise en place rapide d'un réseau ad-hoc, sans planification préalable
ni contrôleur central.
### Principe du réseau maillé (Mesh)
* Chaque ESP32 ou ESP8266 fonctionne comme un nœud du réseau.
* Les nœuds communiquent directement entre eux via Wi-Fi sans avoir besoin d’un
* routeur central.
* Les messages peuvent passer par plusieurs nœuds pour atteindre leur destination, ce
* qui étend la portée du réseau.
* Si un nœud tombe ou est retiré, le réseau se réorganise automatiquement pour que la
* communication continue (auto-guérison).
### La bibliothèque painlessMesh
* Permet de créer rapidement un réseau maillé avec peu de code.
* Gère automatiquement :
La découverte des nœuds voisins.
La transmission et le relais des messages.
La reconnexion si un nœud disparaît.
* Compatible avec ESP32 et ESP8266, en Wi-Fi et Bluetooth.
### Avantages :
* Résilience : messages toujours relayés même si certains nœuds tombent.
* Autonomie : pas besoin d’internet, le réseau fonctionne en local (local-first).
* Extensible : on peut ajouter facilement de nouveaux nœuds pour couvrir plus de zones.
* Simplicité : facile à déployer et à programmer pour des projets d’alerte et de
* communication d’urgence.
### Exemple d’utilisation typique
* Un citoyen envoie un message → il traverse le réseau mesh → atteint l’autorité civile.
* L’autorité retransmet les informations → tous les nœuds du réseau les reçoivent
* automatiquement.


## Qu’est-ce que PlatformIO ?
PlatformIO est un environnement de développement intégré (IDE) pour microcontrôleurs.
Il fonctionne dans VS Code et te permet de :
* Compiler et uploader ton code sur des cartes comme ESP32, Arduino, STM32…
* Gérer facilement les librairies (comme PainlessMesh)
* Superviser le moniteur série
* Configurer plusieurs cartes et frameworks dans le même projet
### Structure d’un projet PlatformIO
MonProjet/
│
├─ platformio.ini ← fichier de configuration principal
├─ src/ ← ton code source
│ └─ main.cpp ← fichier principal où tu écris ton programme
├─ lib/ ← librairies supplémentaires que tu peux ajouter manuellement
├─ include/ ← fichiers d’en-tête (.h) si tu veux organiser ton code
└─ .pio/ ← fichiers temporaires générés par PlatformIO (ne touche pas)
platformio.ini : C’est le fichier de configuration qui dit à PlatformIO :
* Quelle carte (board)
* Quel framework (framework = arduino par exemple)
* Les librairies à installer (lib_deps)
* La vitesse du moniteur série (monitor_speed)
src/main.cpp : C’est le fichier principal.
* setup() : appelé une seule fois au démarrage
* loop() : appelé en boucle
Compiler et uploader
1. Brancher l’ESP32 via USB
2. Dans VS Code → PlatformIO Toolbar → Upload
3. Pour voir le moniteur série → PlatformIO Toolbar → Monitor