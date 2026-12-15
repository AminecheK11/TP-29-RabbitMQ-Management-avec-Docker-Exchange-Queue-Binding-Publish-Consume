
# TP 29 — RabbitMQ avec Docker
## Exchange, Queue, Binding, Publication et Consommation de Messages

**Réalisé par :** Amine CHEKKOURI  
**Établissement :** EMSI Marrakech  
**Filière :** Informatique et Réseaux (5IIR)  
**Année universitaire :** 2026–2027  
**Environnement :** Windows — Docker Desktop — RabbitMQ Management

---

## 1. Objectif du TP

L'objectif de ce travail pratique est de déployer RabbitMQ dans un conteneur Docker et de mettre en œuvre un mécanisme de messagerie asynchrone à travers son interface d'administration RabbitMQ Management.

Le travail porte sur la création d'un exchange, la configuration d'une queue, la mise en place d'un binding, puis la publication et la consommation d'un message.

Les manipulations permettent également de comprendre le routage des messages et les différents modes d'acquittement.

---

## 2. Environnement technique

| Composant | Configuration |
|---|---|
| Système d'exploitation | Windows |
| Conteneurisation | Docker Desktop |
| Terminal | Windows PowerShell |
| Image Docker | `rabbitmq:4-management` |
| Version RabbitMQ | 4.4.2 |
| Version Erlang | 29.2 |
| Conteneur | `rabbitmq` |
| Port AMQP | `5672` |
| Port Management | `15672` |
| Interface Web | http://localhost:15672 |
| Virtual host | `/` |

La version 4.4.2 de RabbitMQ est utilisée à la place de la version 3.12.9 indiquée dans le support du TP. Les fonctionnalités nécessaires aux manipulations restent compatibles.

---

## 3. Vérification du conteneur RabbitMQ

RabbitMQ est exécuté dans un conteneur Docker à partir de l'image officielle intégrant l'interface Management.

### 3.1. Image Docker

L'image utilisée est :

```powershell
docker pull rabbitmq:4-management
```

### 3.2. Configuration du conteneur

La configuration correspond à la commande suivante :

```powershell
docker run -d --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:4-management
```

**Explication :**

- `-d` : exécute le conteneur en arrière-plan.
- `--name rabbitmq` : attribue un nom au conteneur.
- `-p 5672:5672` : expose le port AMQP.
- `-p 15672:15672` : expose l'interface RabbitMQ Management.

Le conteneur existant a été démarré avec :

```powershell
docker start rabbitmq
```

Son état a été vérifié avec :

```powershell
docker ps --filter "name=^/rabbitmq$"
```

La vérification dans Docker Desktop confirme que le conteneur est en cours d'exécution et que les deux ports sont exposés.

### Capture 1 — Conteneur RabbitMQ dans Docker Desktop

<img width="1277" height="264" alt="cap1_tp29" src="https://github.com/user-attachments/assets/3b6a24e9-74b0-4506-8493-1b603cbb7ded" />


---

## 4. Accès à RabbitMQ Management

L'interface d'administration est accessible depuis le navigateur :

**URL :** http://localhost:15672

L'authentification locale est effectuée avec les identifiants par défaut :

- **Username :** `guest`
- **Password :** `guest`

La page **Overview** permet de consulter l'état général du broker RabbitMQ, notamment :

- Les connexions et les canaux.
- Les exchanges et les queues.
- Les consommateurs.
- L'utilisation de la mémoire.
- L'espace disque disponible.
- La durée de fonctionnement du nœud.

---

## 5. Création de l'exchange

Un exchange reçoit les messages publiés par les producteurs et détermine leur destination en fonction de son type et des règles de routage configurées.

Dans l'onglet **Exchanges**, un nouvel exchange a été créé avec les paramètres suivants :

| Paramètre | Valeur |
|---|---|
| Name | `2iteExchange` |
| Type | `direct` |
| Durability | `Durable` |
| Durable | `true` |
| Virtual host | `/` |

Le type **direct** utilise une correspondance exacte entre la routing key du message et celle du binding.

La propriété `durable: true` permet de conserver la définition de l'exchange après le redémarrage du broker.

---

## 6. Création de la queue

Une queue permet de stocker les messages jusqu'à leur récupération par un consommateur.

Dans l'onglet **Queues and Streams**, une nouvelle queue a été créée.

### Configuration

| Paramètre | Valeur |
|---|---|
| Name | `2iteQueue` |
| Type | `Classic` |
| Durability | `Durable` |
| Virtual host | `/` |

La queue créée apparaît dans la liste avec le type `classic` et l'état `running`.

La durabilité permet de conserver sa définition après un redémarrage de RabbitMQ.

### Capture 2 — Création et vérification de la queue

<img width="898" height="615" alt="cap2_tp29" src="https://github.com/user-attachments/assets/df0bea94-3628-4a72-ad1d-316dc58caef3" />


---

## 7. Configuration du binding

Le binding établit une liaison entre un exchange et une queue.

Il permet de définir la destination des messages reçus par l'exchange.

### Configuration réalisée

| Élément | Valeur |
|---|---|
| Exchange | `2iteExchange` |
| Queue | `2iteQueue` |
| Routing key | Vide |
| Type d'exchange | `direct` |

Le binding a été configuré depuis la page de l'exchange `2iteExchange`, dans la section **Bindings**.

La routing key est laissée vide, conformément aux consignes du TP.

Avec un exchange de type direct, la clé utilisée lors de la publication doit correspondre exactement à celle du binding.

### Capture 3 — Exchange et binding vers la queue

<img width="1013" height="716" alt="cap3_tp29" src="https://github.com/user-attachments/assets/9980afef-d615-4279-8bcf-dfe60317ef0f" />


La capture confirme :

- L'existence de `2iteExchange`.
- Le type `direct`.
- La propriété `durable: true`.
- La liaison vers `2iteQueue`.
- L'absence de routing key.

---

## 8. Publication d'un message

La publication a été réalisée depuis la section **Publish message** de l'exchange `2iteExchange`.

### Paramètres de publication

| Paramètre | Valeur |
|---|---|
| Exchange | `2iteExchange` |
| Routing key | Vide |
| Payload | `Hi I'm Amine from RabbitMQ WebUI` |

### Message envoyé

```text
Hi I'm Amine from RabbitMQ WebUI
```

Lors de la publication, RabbitMQ reçoit le message dans l'exchange puis applique le binding configuré.

La routing key étant vide dans les deux configurations, le message est transmis à `2iteQueue`.

---

## 9. Vérification de la réception du message

Après la publication, la queue `2iteQueue` a été consultée dans l'interface RabbitMQ Management.

### Résultats observés

| Indicateur | Valeur |
|---|---|
| Ready | 1 |
| Unacked | 0 |
| Total | 1 |

**Interprétation :**

- `Ready = 1` : un message attend sa récupération.
- `Unacked = 0` : aucun message n'est actuellement en attente d'acquittement.
- `Total = 1` : la queue contient un message.

Ces résultats confirment que le message publié a bien atteint la queue.

### Capture 4 — Message reçu dans la queue

<img width="1257" height="518" alt="cap4_tp29" src="https://github.com/user-attachments/assets/c0b5a774-acec-4508-97d7-7214dcb6e0e3" />


---

## 10. Lecture du message sans suppression

La première lecture a été effectuée depuis la section **Get messages**.

### Paramètres utilisés

| Paramètre | Valeur |
|---|---|
| Ack Mode | `Nack message requeue true` |
| Encoding | `Auto string / base64` |
| Messages | `1` |

Le mode `Nack message requeue true` permet de récupérer le contenu d'un message et de le replacer dans la queue.

Cette méthode permet de tester la lecture sans supprimer définitivement le message.

### Résultat obtenu

**Exchange :** `2iteExchange`  
**Routing key :** vide  
**Delivery mode :** `2`  
**Payload :**

```text
Hi I'm Amine from RabbitMQ WebUI
```

Le message a été affiché correctement avec une taille de 32 octets.

### Capture 5 — Lecture du payload avec réinsertion

<img width="605" height="640" alt="cap5_tp29" src="https://github.com/user-attachments/assets/41943f62-6a7c-452b-a5c3-69cc4f3e7b49" />


---

## 11. Vérification après réinsertion

Après la lecture avec `Nack message requeue true`, l'état de la queue a été vérifié.

### Résultats

| Indicateur | Valeur |
|---|---|
| Ready | 1 |
| Unacked | 0 |
| Total | 1 |

Ces valeurs montrent que le message reste disponible après sa lecture.

Le mécanisme de réinsertion fonctionne donc conformément au comportement attendu.

### Capture 6 — Message toujours disponible dans la queue

<img width="1048" height="566" alt="cap6_tp29" src="https://github.com/user-attachments/assets/884fa402-e22f-4094-a8af-cd0f2d87981b" />


---

## 12. Consommation avec acquittement

La dernière étape du TP consiste à consommer le message avec acquittement.

Dans RabbitMQ Management 4.4.2, l'option correspondante est **Automatic ack**.

### Paramètres

| Paramètre | Valeur |
|---|---|
| Ack Mode | `Automatic ack` |
| Encoding | `Auto string / base64` |
| Messages | `1` |

Contrairement à `Nack message requeue true`, ce mode permet de récupérer le message et de le retirer de la queue.

### Résultat attendu après consommation

| Indicateur | Valeur attendue |
|---|---|
| Ready | 0 |
| Unacked | 0 |
| Total | 0 |

**Vérification finale :** à confirmer après exécution de l'acquittement.

### Capture complémentaire — Queue vide après consommation

<!-- Ajouter une capture authentique uniquement après avoir vérifié Ready = 0 et Total = 0. -->

---

## 13. Synthèse des résultats

| Opération | Résultat |
|---|---|
| Démarrage de RabbitMQ avec Docker | Réussi |
| Accès à RabbitMQ Management | Réussi |
| Création de l'exchange `2iteExchange` | Réussi |
| Configuration de l'exchange `direct` | Réussi |
| Création de la queue `2iteQueue` | Réussi |
| Configuration du binding | Réussi |
| Publication du message | Réussi |
| Réception du message | Réussi |
| Lecture du payload | Réussi |
| Lecture avec réinsertion | Réussi |
| Vérification du message après réinsertion | Réussi |
| Consommation avec acquittement | À confirmer |

---

## 14. Conclusion

Dans ce TP, nous avons utilisé Docker pour exécuter RabbitMQ et son interface Management. Nous avons créé un exchange 2iteExchange de type direct, une queue 2iteQueue, puis établi un binding entre les deux avec une clé de routage vide.

Nous avons ensuite publié le message Hi I'm Amine from RabbitMQ WebUI et vérifié sa réception dans la queue à l'aide du compteur Ready. Enfin, nous avons testé la lecture avec l'option Nack message requeue true, qui permet de consulter le message sans le supprimer de la queue.

Les différentes vérifications ont confirmé le bon fonctionnement de l'exchange, du binding et de la réception des messages dans RabbitMQ.

---

**Réalisé par : Amine CHEKKOURI**  
**EMSI Marrakech — 5IIR**  
**Année universitaire : 2026–2027**
