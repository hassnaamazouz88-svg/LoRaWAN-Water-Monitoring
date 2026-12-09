# Étape 1 : Déploiement de ChirpStack (Docker, EU868)

Ce document décrit comment démarrer le serveur de réseau LoRaWAN et reproduire la configuration ChirpStack utilisée dans le projet. La configuration faite dans l'interface est enregistrée dans la base PostgreSQL **locale** de chaque machine : chaque membre de l'équipe doit donc la recréer avec les valeurs ci-dessous.

## 1. Prérequis

- Windows 11 avec WSL2 et Docker Desktop (état « Engine running »)
- Git, configuré avant le clonage : `git config --global core.autocrlf input`
- Accès au dépôt GitHub `LoRaWAN-Water-Monitoring`

Vérification :

```powershell
docker --version
docker compose version
docker run hello-world
git --version
```

## 2. Démarrage de la stack

```powershell
git clone https://github.com/hassnaamazouz88-svg/LoRaWAN-Water-Monitoring.git
cd LoRaWAN-Water-Monitoring\infra
docker compose up -d
docker compose ps
```

Tous les services doivent être à l'état « running » (chirpstack, chirpstack-gateway-bridge, mosquitto, postgres, redis, et selon la version chirpstack-rest-api).

Interface web : http://localhost:8080 (compte initial `admin` / `admin`, mot de passe à changer à la première connexion).

### Ports utilisés

| Port | Service | Usage |
|---|---|---|
| 8080/tcp | ChirpStack | Interface web et API |
| 1700/udp | Gateway Bridge | Réception du trafic du simulateur (Semtech UDP) |
| 1883/tcp | Mosquitto | Broker MQTT |

## 3. Configuration appliquée dans les fichiers

| Fichier | Réglage |
|---|---|
| `infra/configuration/chirpstack/chirpstack.toml` | `enabled_regions = ["eu868"]` |
| `infra/configuration/chirpstack/chirpstack.toml` | `secret` remplacé par une valeur aléatoire (partagée dans le dépôt, usage développement uniquement) |
| `infra/configuration/chirpstack/region_eu868.toml` | `id = "eu868"` et `topic_prefix = "eu868"` |
| Configuration du Gateway Bridge | topics MQTT préfixés par `eu868/gateway/...`, identique au préfixe de la région |

Le préfixe MQTT doit être identique entre la région ChirpStack et le Gateway Bridge, sinon les trames de la passerelle ne sont jamais vues par ChirpStack.

## 4. Configuration dans l'interface ChirpStack

À créer dans le tenant par défaut, dans cet ordre.

### 4.1 Device profile

| Champ | Valeur |
|---|---|
| Name | `compteur-eau-eu868` |
| Region | EU868 |
| MAC version | LoRaWAN 1.0.3 |
| Regional parameters revision | A |
| Expected uplink interval (secs) | 900 |
| Device supports OTAA | activé |
| Class-B / Class-C | désactivés (classe A) |
| Payload codec | JavaScript functions (décodeur ajouté à l'étape 3) |

### 4.2 Application

| Champ | Valeur |
|---|---|
| Name | `compteurs-eau` |

### 4.3 Passerelle

| Champ | Valeur |
|---|---|
| Name | `passerelle-sim-1` |
| Gateway ID (EUI64) | `0102030405060708` |

### 4.4 Compteur

| Champ | Valeur |
|---|---|
| Name | `compteur-001` |
| Device EUI | `1000000000000001` |
| Join EUI | `0000000000000000` |
| Device profile | `compteur-eau-eu868` |
| Application key (onglet OTAA keys) | `00112233445566778899AABBCCDDEEFF` |

Ces identifiants et cette clé sont des valeurs de simulation, sans lien avec de vrais équipements. Ils devront être saisis à l'identique dans LWN-Simulator (étape 2).

## 5. Vérifications

- [ ] `docker compose ps` : tous les services sont « running »
- [ ] Connexion à http://localhost:8080 réussie, mot de passe admin changé
- [ ] Device profile `compteur-eau-eu868` créé avec la région EU868
- [ ] Application `compteurs-eau` créée
- [ ] Passerelle `passerelle-sim-1` créée (état « jamais vue » tant que le simulateur n'est pas lancé)
- [ ] Compteur `compteur-001` créé avec sa clé OTAA

Pour observer les messages MQTT (utile pour les étapes suivantes) :

```powershell
docker compose exec mosquitto mosquitto_sub -t "#" -v
```

## 6. Captures d'écran

À ajouter dans `docs/img/` puis référencer ici :

- `docker compose ps` avec tous les services en cours d'exécution
- Device profile (onglets General, Join, Codec)
- Liste des passerelles et de l'application
- Compteur `compteur-001` avec ses clés OTAA

## 7. Dépannage

| Symptôme | Piste |
|---|---|
| `error during connect` | Docker Desktop n'est pas lancé |
| Le service `chirpstack` redémarre en boucle | `docker compose logs chirpstack` : erreur de syntaxe dans un `.toml` ou PostgreSQL pas encore prêt |
| EU868 absent de la liste des régions | Région non activée dans `chirpstack.toml`, ou ChirpStack non redémarré (`docker compose up -d --force-recreate chirpstack`) |
| Port 8080, 1883 ou 1700 déjà utilisé | Libérer le port ou modifier le mapping dans `docker-compose.yml` |
| Erreurs `\r` dans les conteneurs | Fins de ligne CRLF : vérifier `autocrlf` et `.gitattributes`, puis recloner |

## 8. Suite

Étape 2 : simulation de la passerelle et des compteurs avec LWN-Simulator, en reprenant exactement le Gateway ID, le DevEUI et l'AppKey du paragraphe 4.