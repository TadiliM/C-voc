# C-voc

**Piloter des objets connectés à la voix, avec un LLM qui tourne en local.**

Tu dis « allume le ventilo s'il fait plus de 25° », C-voc comprend la phrase, lit la température sur un capteur, puis déclenche l'action sur un microcontrôleur. Tout se passe sur nos machines : pas de cloud, pas d'API payante.

Le point original du projet : **chaque carte ESP32 annonce elle-même ce qu'elle sait faire** au démarrage (« je sais lire la température », « je sais tourner un servo entre 0 et 180° »). Le LLM découvre ces capacités tout seul. On branche une nouvelle carte, elle devient pilotable sans toucher une ligne du code côté PC. C'est l'idée de MCP (le protocole qui permet aux IA d'utiliser des outils), adaptée aux microcontrôleurs.

> Projet réalisé en binôme sur 4 semaines (21/12/2026 → 17/01/2027) : une partie systèmes embarqués (ISIMA) et une partie génie logiciel (ENSIIE), 100 % C++.

---

## Sommaire

- [Ce que fait C-voc](#ce-que-fait-c-voc)
- [Architecture](#architecture)
- [Le protocole](#le-protocole)
- [Organisation du dépôt](#organisation-du-dépôt)
- [Matériel](#matériel)
- [Stack technique](#stack-technique)
- [Installation et lancement](#installation-et-lancement)
- [Ajouter un outil sur une carte](#ajouter-un-outil-sur-une-carte)
- [Sécurité](#sécurité)
- [Tests et CI](#tests-et-ci)
- [Comment on travaille à deux](#comment-on-travaille-à-deux)
- [Planning](#planning)
- [Résultats](#résultats)
- [Équipe](#équipe)

---

## Ce que fait C-voc

- **Commande vocale hors ligne** : reconnaissance vocale avec whisper.cpp, en appuyant sur une touche pour parler.
- **Compréhension par un LLM local** : llama.cpp avec un petit modèle (Qwen2.5 3B, quantifié en 4 bits) qui transforme la phrase en appel d'outil.
- **Découverte automatique des cartes** : chaque ESP32 publie sa liste d'outils en MQTT. Le prompt du LLM est reconstruit à chaque fois qu'une carte apparaît ou disparaît.
- **Appels fiables** : une grammaire GBNF oblige le LLM à répondre par un appel d'outil en JSON valide, jamais par du texte libre.
- **Double vérification** : la carte revérifie chaque paramètre avant d'agir. Si le LLM se trompe, l'action est refusée.
- **Commandes en plusieurs étapes** : « si la température dépasse 25°, allume le ventilo » donne une lecture, une comparaison, puis une action.
- **Branchement à chaud** : une carte débranchée est détectée (message « last will » de MQTT) et retirée des outils disponibles.

## Architecture

```mermaid
flowchart LR
    mic([Micro]) --> stt[whisper.cpp<br/>voix → texte]
    stt --> agent[Agent C++<br/>prompt + grammaire GBNF]
    agent <--> llm[llama.cpp<br/>Qwen2.5 3B]
    agent <--> broker[(Mosquitto<br/>serveur MQTT)]
    broker <--> esp1[ESP32 n°1<br/>capteur BME280]
    broker <--> esp2[ESP32 n°2<br/>LED + servo]
```

**Côté PC (`host/`)** : une appli C++ qui écoute le micro, convertit la voix en texte, construit le prompt à partir des listes d'outils reçues, interroge le LLM, puis envoie l'appel à la bonne carte.

**Côté cartes (`firmware/`)** : un firmware ESP32 qui se connecte au Wi-Fi et à MQTT, publie sa liste d'outils, exécute les appels reçus et renvoie le résultat.

**Entre les deux (`protocol/`)** : le format des messages. C'est le contrat qui permet à chacun d'avancer de son côté sans attendre l'autre.

### Exemple de bout en bout

1. La carte `esp32-salon` démarre et publie sa liste d'outils sur `cvoc/devices/esp32-salon/manifest`.
2. L'appli PC la reçoit et ajoute ses outils au prompt du LLM.
3. L'utilisateur dit : « mets le servo à 90 degrés ».
4. whisper.cpp transcrit la phrase, le LLM répond `{"tool": "regler_servo", "args": {"angle": 90}}`.
5. L'appli publie l'appel sur `cvoc/devices/esp32-salon/call`.
6. La carte vérifie que 90 est bien entre 0 et 180, tourne le servo, puis répond sur `cvoc/devices/esp32-salon/result`.

## Le protocole

La spécification complète est dans [`protocol/spec.md`](protocol/spec.md). En résumé :

| Topic MQTT | Sens | Contenu |
|---|---|---|
| `cvoc/devices/<id>/manifest` | carte → PC (retenu) | liste des outils de la carte |
| `cvoc/devices/<id>/call` | PC → carte | appel d'un outil |
| `cvoc/devices/<id>/result` | carte → PC | résultat ou erreur |
| `cvoc/devices/<id>/status` | carte → PC (retenu, last will) | `online` / `offline` |

**Liste d'outils publiée par une carte**

```json
{
  "device_id": "esp32-salon",
  "protocol": "0.1",
  "tools": [
    {
      "name": "lire_temperature",
      "description": "Température ambiante en °C",
      "params": {}
    },
    {
      "name": "regler_servo",
      "description": "Oriente le servo",
      "params": { "angle": { "type": "int", "min": 0, "max": 180 } }
    }
  ]
}
```

**Appel**

```json
{ "call_id": "c-42", "tool": "regler_servo", "args": { "angle": 90 } }
```

**Réponse**

```json
{ "call_id": "c-42", "ok": true, "value": 90 }
```

```json
{ "call_id": "c-43", "ok": false, "error": "PARAM_OUT_OF_RANGE", "detail": "angle doit être entre 0 et 180" }
```

## Organisation du dépôt

```
C-voc/
├── firmware/                 # ESP32 (C++, PlatformIO)
│   ├── lib/tool_registry/    # librairie de déclaration des outils
│   ├── include/
│   └── src/
├── host/                     # appli PC (C++20, CMake)
│   ├── src/
│   └── grammar/tool_call.gbnf
├── protocol/                 # contrat entre les deux parties
│   ├── spec.md
│   └── examples/             # listes d'outils et messages d'exemple
├── tests/mock_device/        # fausse carte simulée pour la CI
├── bench/                    # mesures de latence
├── docker-compose.yml        # serveur MQTT Mosquitto
└── .github/workflows/ci.yml
```

## Matériel

Environ 25 € au total :

| Composant | Rôle |
|---|---|
| 2 × ESP32 | les deux cartes pilotées |
| Capteur BME280 | température, humidité, pression |
| LED + résistance | sortie simple pour les tests |
| Servo SG90 | actionneur |
| PC avec micro | reconnaissance vocale + LLM |

## Stack technique

| Partie | Outils |
|---|---|
| Firmware | C++, PlatformIO, framework Arduino pour ESP32, client MQTT |
| Appli PC | C++20, CMake, llama.cpp, whisper.cpp, client MQTT, nlohmann/json |
| Communication | MQTT (Mosquitto dans Docker) |
| Tests | GoogleTest, fausse carte simulée en C++ |
| Qualité | GitHub Actions, clang-tidy, sanitizers |

## Installation et lancement

> Ces étapes décrivent l'objectif. Elles fonctionneront à la fin de la semaine 1, et seront mises à jour au fil du projet.

**Prérequis** : Docker, CMake ≥ 3.20, un compilateur C++20, PlatformIO, et les modèles à télécharger dans `models/` (Qwen2.5 3B Instruct en GGUF Q4, whisper `base`).

```bash
# 1. on lance le serveur MQTT
docker compose up -d

# 2. on compile l'appli PC
cmake -S host -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j

# 3. on flashe une carte (avant, copie secrets.example.h en firmware/include/secrets.h
#    et mets-y ton Wi-Fi, t'inquiète il est pas versionné)
cd firmware && pio run -t upload

# 4. et c parti
./build/cvoc --model models/qwen2.5-3b-instruct-q4_k_m.gguf \
             --whisper models/ggml-base.bin \
             --broker localhost:1883
```

Sans matériel, la fausse carte permet de tout tester :

```bash
./build/mock_device --id esp32-test
```

## Ajouter un outil sur une carte

L'objectif de la librairie `tool_registry` : déclarer un outil en quelques lignes, la liste publiée se met à jour toute seule.

```cpp
registry.add("regler_servo", "Oriente le servo",
             { Param::Int("angle", 0, 180) },
             [](const Args& args) {
                 servo.write(args.getInt("angle"));
                 return Result::ok(args.getInt("angle"));
             });
```

Aucun changement n'est nécessaire côté PC : au prochain démarrage de la carte, le LLM connaît le nouvel outil.

## Sécurité

Un LLM peut se tromper, donc on ne lui fait pas confiance aveuglément :

- **Grammaire GBNF** : le LLM ne peut produire qu'un appel d'outil JSON valide, avec un nom d'outil qui existe vraiment.
- **Vérification côté PC** : les arguments sont comparés aux limites déclarées avant l'envoi.
- **Vérification côté carte** : la carte refuse tout paramètre hors limites, même si le reste du système a laissé passer l'erreur.
- **Journal** : chaque action déclenchée est enregistrée (phrase, appel, résultat).

## Tests et CI

Chaque pull request déclenche GitHub Actions :

- compilation de l'appli PC et du firmware ;
- tests unitaires (GoogleTest) ;
- tests de bout en bout avec Mosquitto et la fausse carte, sans matériel ;
- analyse statique (clang-tidy) et sanitizers (ASan, UBSan).

## Comment on travaille à deux

- `main` est protégée : on n'y pousse jamais directement.
- Une branche par tâche : `feat/T08-tool-registry`, `fix/...`.
- Chaque pull request est relue par l'autre, et la CI doit être verte avant de fusionner.
- Messages de commit au format Conventional Commits : `feat(firmware): ajoute l'outil servo`.
- Une issue par tâche du planning (T01, T02…), liée à sa pull request.
- Les fichiers dont l'autre a besoin (protocole, listes d'outils, grammaire…) ont une date de publication fixée dans notre planning partagé, pour que personne n'attende.

## Planning

| Semaine | Objectif |
|---|---|
| S1 · 21/12 → 27/12 | Dépôt, protocole, CI. Une carte publie sa liste d'outils, une commande tapée au clavier déclenche un outil |
| S2 · 28/12 → 03/01 | Librairie d'outils, 3-4 outils réels, grammaire GBNF, fausse carte pour les tests |
| S3 · 04/01 → 10/01 | Voix avec whisper.cpp, 2e carte branchée à chaud, commandes en plusieurs étapes, mesures de latence |
| S4 · 11/01 → 17/01 | Intégration, corrections, documentation, vidéo de démo, version 1.0 |

## Résultats

À venir (semaine 3) : latence de la phrase prononcée jusqu'à l'action, détaillée par étape (voix → texte, LLM, MQTT, exécution).

## Équipe

| | Rôle |
|---|---|
| Ahmed Ladhari (ISIMA, systèmes embarqués) | firmware ESP32, librairie d'outils, protocole, mesures |
| Mohamed Tadili (ENSIIE, génie logiciel) | appli PC, intégration LLM et voix, tests, CI |
