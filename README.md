# SubRosa — Proxy

Le reverse proxy Traefik du serveur de SubRosa : le seul point d'entrée sur les ports 80 et 443. `subrosa-wrapper` le déploie avec le reste de l'écosystème.

Ce dépôt déclare tout ce qui est exposé : les routes, et ce qui leur est commun (HTTPS, certificats Let's Encrypt, options TLS, en-têtes de sécurité et limite de requêtes). Traefik n'a aucun accès à l'API Docker, et les autres dépôts n'ont aucun label Traefik.

C'est le même proxy qu'`econoris-proxy`, avec les routes de SubRosa et la mise en tampon des envois de coffres : chaque écosystème tourne sur son propre serveur. Sur un même serveur, un seul Traefik peut écouter les ports 80 et 443 : il faudrait alors réunir les routes dans un seul proxy.

# Table des matières

- [SubRosa — Proxy](#subrosa--proxy)
- [Table des matières](#table-des-matières)
- [Structure](#structure)
- [Ce qui est exposé](#ce-qui-est-exposé)
- [Mettre en service](#mettre-en-service)
- [Exposer un service](#exposer-un-service)
- [Mise en tampon des envois](#mise-en-tampon-des-envois)
- [Limite de requêtes](#limite-de-requêtes)
- [Mettre à jour Traefik](#mettre-à-jour-traefik)
- [Sécurité](#sécurité)

# Structure

```
subrosa-proxy/
├── docker-compose.yml          ← Traefik
├── .env.example                ← réglages de cette machine
└── dynamic/
    ├── routes.yml              ← tout ce qui est exposé : domaines, services et mise en tampon des envois
    ├── rate-limit.yml          ← limite de requêtes par IP
    ├── security-headers.yml    ← en-têtes appliqués à toutes les routes
    └── tls.yml                 ← options TLS de toutes les routes
```

# Ce qui est exposé

| Domaine | Service |
|---|---|
| `subrosa.florobart.fr` | `subrosa-vitrine`, port 8080 |
| `api.subrosa.florobart.fr` | `subrosa-api`, port 80 |
| `app.subrosa.florobart.fr` | `subrosa-app` (version web), port 8080 |

Les trois domaines doivent pointer vers le serveur (enregistrements `A`, et `AAAA` si le serveur a une adresse IPv6) avant le premier démarrage : Let's Encrypt vérifie chaque domaine en HTTP avant de délivrer son certificat.

L'application Android, Linux ou Windows appelle directement `api.subrosa.florobart.fr`. La version web n'est servie que comme fichiers statiques : c'est la page, dans le navigateur, qui appelle ensuite `api.subrosa.florobart.fr`.

# Mettre en service

Il n'y a rien à lancer depuis ce dépôt : tout passe par `subrosa-wrapper`, dont le README décrit la mise en service.

Le réglage de cette machine se trouve dans `env/proxy/.env` du wrapper. `LETSENCRYPT_EMAIL` doit y être rempli.

Compose crée le réseau `traefik-net` avec IPv6. Sans IPv6 sur ce réseau, Docker relaierait les visiteurs IPv6 en IPv4 et leur adresse serait perdue : ils partageraient tous la même limite de requêtes.

# Exposer un service

1. Dans le `docker-compose.yml` du dépôt, le service rejoint son propre réseau interne :

    ```yaml
    services:
      subrosa-mon-service:
        networks:
          - subrosa-mon-service-net

    networks:
      subrosa-mon-service-net:
        name: subrosa-mon-service-net
        internal: true
    ```

2. Dans `docker-compose.override.yml` du wrapper, Traefik rejoint ce réseau :

    ```yaml
    services:
      traefik:
        networks:
          - subrosa-mon-service-net
    ```

3. Dans `dynamic/routes.yml` de ce dépôt, déclarer son routeur et son service. Traefik joint le service par son nom :

    ```yaml
    http:
      routers:
        subrosa-mon-service:
          rule: "Host(`mon-service.subrosa.florobart.fr`)"
          entryPoints:
            - websecure
          service: subrosa-mon-service

      services:
        subrosa-mon-service:
          loadBalancer:
            servers:
              - url: "http://subrosa-mon-service:8080"
            healthCheck:
              path: /
              interval: 10s
              timeout: 5s
    ```

Il n'y a rien d'autre à déclarer : le certificat `le`, les en-têtes de sécurité et la limite de requêtes s'appliquent par défaut.

⚠️ **Ne pas écrire de clé `tls` dans un routeur.** Traefik n'applique le certificat par défaut qu'aux routes sans aucune configuration TLS : la route servirait un certificat invalide. Si la route doit préciser son TLS, utiliser `tls.certResolver: le`.

**Le service ne publie aucun port.** C'est la responsabilité de chaque dépôt : un port publié contourne Traefik, donc le HTTPS et la limite de requêtes, et Docker l'ouvre même si le pare-feu du serveur le bloque.

Si un service est arrêté, sa route reste déclarée : le visiteur reçoit une erreur `502` ou `503`.

# Mise en tampon des envois

Ce réglage n'existe pas dans `econoris-proxy` : l'API de SubRosa le demande (voir « Mettre les corps en tampon dans Traefik » dans son README).

L'API ne traite que quelques envois de coffre à la fois (2 par défaut), et un envoi garde sa place tant que son corps n'est pas entièrement reçu : quelques appareils qui envoient lentement pourraient occuper toutes les places. Traefik reçoit donc **le corps entier d'un envoi** avant de le transmettre à l'API, qui ne garde plus sa place que le temps d'un transfert sur le réseau Docker.

- **Seuls les envois passent par le tampon** : le routeur `subrosa-api-uploads` prend les requêtes `POST` et `PUT` de l'API (`POST /vaults` et `PUT /vaults/:id/content`) et leur applique le middleware `subrosa-api-buffering`. Les téléchargements restent sur le routeur `subrosa-api`, sans tampon : Traefik garderait sinon chaque coffre téléchargé en entier, alors que l'API l'envoie par morceaux de 1 Mio.
- **33 Mio au plus** : un corps plus grand reçoit `413` de Traefik, sans que l'API soit appelée. Elle refuse elle-même un coffre de plus de 32 Mio.
- **Le premier Mio en mémoire, le reste dans `/tmp`** : un `tmpfs` de 128 Mio, le seul dossier où Traefik peut écrire en dehors des certificats. Il borne les envois gardés en même temps : une fois plein, l'envoi qui ne peut plus y écrire échoue (`500`), sans gêner les autres requêtes. Ce `tmpfs` est en mémoire : la limite mémoire du conteneur passe de 256 à 384 Mio pour que Traefik garde ses 256 Mio.

Traefik coupe toujours une requête qui n'est pas reçue en entier en 60 secondes (le `readTimeout` par défaut de Traefik 3) : un coffre de 32 Mio demande donc encore un débit montant d'environ 4,5 Mbit/s. Seuls les coffres avec de grosses pièces jointes approchent cette taille.

Pour vérifier le tampon après un déploiement, synchroniser un coffre de plus de 1 Mio : l'envoi doit réussir, sans erreur `500` dans `docker compose logs traefik`.

# Limite de requêtes

Chaque adresse IP a droit à **30 requêtes par seconde en continu, avec des pics jusqu'à 150**. Au-delà, Traefik répond `429`. Le compteur est séparé pour chaque route : les envois de coffres (`subrosa-api-uploads`) ont donc le leur. En IPv6, toutes les adresses d'un même `/64` comptent pour une seule.

Le réglage est dans `dynamic/rate-limit.yml`, où le calcul est expliqué. Une modification part au prochain `deploy.sh` du wrapper, une fois sur `main`.

Un routeur de `dynamic/routes.yml` peut ajouter une limite plus stricte, par exemple sur la connexion. Une limite plus large que celle-ci n'aurait aucun effet.

# Mettre à jour Traefik

L'image est figée sur une version et un digest, donc **les correctifs de sécurité ne s'installent pas seuls**. Dependabot ([.github/dependabot.yml](.github/dependabot.yml)) vérifie chaque mois les nouvelles versions et ouvre une pull request vers `dev` qui change la version et le digest dans les deux services de `docker-compose.yml`. Traefik publie souvent : pour une faille urgente, suivre [ses releases](https://github.com/traefik/traefik/releases) sans attendre Dependabot.

Pour mettre à jour à la main, changer la version et le digest des deux lignes `image: traefik:…` de `docker-compose.yml`, toujours ensemble. Une fois la mise à jour publiée sur `main`, lancer le `deploy.sh` du wrapper.

# Sécurité

- **Traefik n'a aucun accès à l'API Docker.** Le socket Docker n'est monté dans aucun conteneur. Si Traefik était compromis, il ne pourrait ni lire les variables, les journaux et les fichiers des autres conteneurs, ni agir sur eux.
- **Un conteneur ne peut pas se déclarer une route.** Seul `dynamic/routes.yml` expose un service : une image piégée ne peut ni s'exposer, ni détourner un domaine.
- **Traefik est le seul lien entre les services exposés.** Chacun a son réseau, sans accès à Internet si possible, et aucun ne peut en joindre un autre. Traefik, lui, les atteint tous : un service ne doit donc pas faire confiance à un appel sous prétexte qu'il vient de son réseau, et une base de données n'a jamais sa place sur un réseau de Traefik.
- **Le HSTS couvre les sous-domaines** : un navigateur qui a visité un domaine refusera le HTTP sur tous ses sous-domaines pendant un an. Tout nouveau sous-domaine doit donc être en HTTPS dès le départ.
- **Un envoi de coffre n'est jamais écrit sur le disque.** Le `tmpfs` de `/tmp` est en mémoire, sans swap (`memswap_limit`), et son contenu disparaît à la fin de chaque requête et à chaque redémarrage. Le coffre y arrive de toute façon dans une enveloppe chiffrée par l'application.
