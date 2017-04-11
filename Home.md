# pronostics

Ce projet a pour but de m'entrainer à utiliser JHipster et toute la stack technique qui vient avec.

L'application permettra de gérer un concours entre amis de pronostics de matchs de foot.

Dans le wiki j'essaierais de détailler au mieux le développement du projet, les difficultés que je rencontrerais ainsi que leurs résolutions.

## Préparer l'environnement

Le plus simple pour commencer à travailler avec JHipster, c'est docker.
Après avoir installé docker sur sa machine, lancer la commande : 

```
docker run --name jhipster -v ~/dev/jhipster:/home/jhipster/app -v ~/.m2:/home/jhipster/.m2 -p 8080:8080 -p 9000:9000 -p 3001:3001 -d -t jhipster/jhipster
```
et une fois l'installation terminée et le container créé, lancer la commande pour se connecter au container :

```
docker exec -it jhipster bash
```

## Initialiser le projet

Dans le container, Créer un répertoire qui contiendra les sources du projet et lancer le générateur jhipster : 

```
mkdir pronos && cd pronos && yo jhipster
```

Le générateur va poser quelques questions à lesquelles il faudra répondre.
J'ai choisi :
* une application monolithique (les micro-services ne sont pas intéressants pour un petit projet)
* Un système d'authentification par session HTTP
* Une base de données MySQL (si on choisit une base H2 en developpement, la base sera accessible, une fois le projet lancé, à cette adresse localhost:8080/h2-console)
* un système de cache hibernate ehcache
* Maven en système de build
* Angular 4

Après avoir répondu aux questions, Jhipster se charge de génerer le projet complet.

## Commiter le projet dans github

Aller dans le répertoire pronos/ et lancer une initialisation de repository git :

```
git init
```

Ajouter tous les fichiers venant d'être générés :

```
git add .
```
Commiter la création du projet :

```
git commit -m "Initialisation du projet"
```

Attacher le repository local au repository distant github

```
git remote add origin https://github.com/ymarec/pronostics.git
git pull origin master
git push
```

## Première entité

Je vais créer un premier type de données dans le projet pour gérer les équipes.

Voici la commande jhipster pour lancer le générateur d'entités :
```
yo jhipster:entity Equipe
```
Le générateur va poser des questions pour ajouter des champs à l'entité qui sera générée.

Pour les équipes, nous avons seulement besoin d'un nom, Jhipster s'occupe de créer un champ identifiant.
Il est possible de configurer des règles de validation, j'ai choisi pour le nom de l'équipe qu'il soit obligatoire et d'une longueur minimale de 3 caractères.

Une fois généré, on peut tester l'application en lançant le serveur intégré au projet : 
```./mvnw```
et accéder à l'interface par l'adresse 
```http://localhost:8080```

# D'autres entités

Je vais maintenant générer une entité pour gérer les matchs.
Le mot _match_ est un mot réservé, mais il est possible d'utiliser ce terme, jhipster l'indiquera et ajoutera un préfixe jhi_.
je préfère toutefois utiliser le terme rencontre.

Pour créer l'entité, je lance donc la commande 
``` yo jhipster:entity rencontre```

Je crée les champs scoreDomicile(Integer), scoreExterieur(Integer), date(LocalTime) sans validateurs.
Je créé ensuite des relations equipeDomicile et equipeExterieur, many-to-one entre rencontre et equipe.

JHipster va alors mettre à jour les fichiers de configuration du projet, créer l'interface Angular et le code backend (API Rest, classes Domain et Repository)

L'application doit pouvoir gérer les matchs de plusieurs championnats, je crée donc une entité Championnat avec un champ nom.

```yo jhipster:entity championnat```

et je veux ajouter une relation entre cette entité championnat et l'entité rencontre que j'ai déjà généré.
Pour cela, je relance le générateur jhipster

```yo jhipster:entity rencontre```

Cette fois-ci, JHipster va me demander si je veux regénérer l'entité ou si je veux la mettre à jour en ajoutant des champs.
Je peux ainsi ajouter un champ -journee- et une relation many-to-one championnat.



