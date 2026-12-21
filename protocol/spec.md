# Protocole C-voc — v0.1 (proposition à relire)

Ce document est le contrat entre le firmware ESP32 et l'appli PC. Tant qu'il n'est pas validé par nous deux (L02, prévu le 22/12), il peut encore changer. Après, toute modification passe par une PR qui met aussi à jour les exemples de `protocol/examples/`.

## 1. Principes

- Transport : **MQTT 3.1.1**, serveur Mosquitto sur le PC (port 1883).
- Format : **JSON en UTF-8**, un objet par message.
- Chaque carte **décrit elle-même ses outils**. L'appli PC n'a aucune liste écrite en dur.
- Les deux côtés vérifient les paramètres : le PC avant d'envoyer, la carte avant d'agir.

## 2. Identifiants

| Élément | Règle | Exemple |
|---|---|---|
| `device_id` | `[a-z0-9-]`, 1 à 32 caractères, unique | `esp32-salon` |
| nom d'outil | `[a-z0-9_]`, 1 à 32 caractères, unique sur la carte | `regler_servo` |
| nom vu par le LLM | `<device_id>.<nom d'outil>` | `esp32-salon.regler_servo` |
| `call_id` | texte unique généré par le PC | `c-000042` |

## 3. Topics

| Topic | Sens | QoS | Retenu | Contenu |
|---|---|---|---|---|
| `cvoc/devices/<id>/status` | carte → PC | 1 | oui | `"online"` ou `"offline"` |
| `cvoc/devices/<id>/manifest` | carte → PC | 1 | oui | liste des outils (§4) |
| `cvoc/devices/<id>/call` | PC → carte | 1 | non | appel (§5) |
| `cvoc/devices/<id>/result` | carte → PC | 1 | non | réponse (§6) |

Le PC s'abonne à `cvoc/devices/+/status`, `cvoc/devices/+/manifest` et `cvoc/devices/+/result`.

## 4. Liste d'outils (`manifest`)

```json
{
  "protocol": "0.1",
  "device_id": "esp32-salon",
  "fw_version": "0.1.0",
  "tools": [
    {
      "name": "regler_servo",
      "description": "Oriente le servo",
      "params": {
        "angle": { "type": "int", "min": 0, "max": 180, "unit": "°", "description": "Angle visé" }
      },
      "returns": { "type": "int", "unit": "°" }
    }
  ]
}
```

**Types de paramètres**

| `type` | Champs en plus | Exemple de valeur |
|---|---|---|
| `int` | `min`, `max` (obligatoires) | `90` |
| `float` | `min`, `max` (obligatoires) | `21.5` |
| `bool` | — | `true` |
| `enum` | `values` (liste de textes) | `"rouge"` |
| `string` | `max_len` | `"bonjour"` |

- Tous les paramètres sont obligatoires en v0.1 (pas de valeur par défaut).
- `description` et `unit` sont facultatifs, mais conseillés : le LLM s'en sert pour choisir le bon outil.
- Taille maximale de la liste : **2048 octets**. Attention, PubSubClient limite les messages à 256 octets par défaut : appeler `client.setBufferSize(2048)` côté ESP32.

## 5. Appel (`call`)

```json
{ "call_id": "c-000042", "tool": "regler_servo", "args": { "angle": 90 } }
```

`tool` est le nom **sans** le préfixe de la carte : le topic indique déjà la carte visée.

## 6. Réponse (`result`)

Succès :

```json
{ "call_id": "c-000042", "ok": true, "value": 90 }
```

Échec :

```json
{ "call_id": "c-000043", "ok": false, "error": "PARAM_OUT_OF_RANGE", "detail": "angle doit être entre 0 et 180" }
```

| Code d'erreur | Quand |
|---|---|
| `UNKNOWN_TOOL` | outil absent de la carte |
| `PARAM_MISSING` | paramètre absent |
| `PARAM_TYPE` | mauvais type |
| `PARAM_OUT_OF_RANGE` | hors `min`/`max`, hors `values`, texte trop long |
| `BUSY` | la carte exécute déjà un appel |
| `HARDWARE_ERROR` | capteur ou actionneur qui ne répond pas |
| `TIMEOUT` | généré par le PC seulement : pas de réponse en 2 s |

## 7. Cycle de vie d'une carte

1. Connexion MQTT avec un **last will** : `status = "offline"`, retenu.
2. Publication de `status = "online"` (retenu), puis de la liste d'outils (retenue).
3. Abonnement à `cvoc/devices/<id>/call`.
4. Coupure (volontaire ou non) : le serveur publie le last will, le PC retire les outils de la carte.
5. Reconnexion : on reprend à l'étape 1.

## 8. Côté PC

- Un `call_id` n'est utilisé qu'une fois. Une réponse avec un `call_id` inconnu est ignorée.
- Sans réponse au bout de **2 s**, l'appel est considéré en échec (`TIMEOUT`).
- Une liste d'outils dont le `protocol` n'a pas la même version majeure est ignorée et signalée dans les logs.
