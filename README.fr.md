# Comprendre les données de Tornado Cash

[Comprendre les données de Tornado Cash](data-guide/README.fr.md)

[English](README.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Français](README.fr.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [Українська](README.uk.md)

Consultez les reçus, le volume des transferts de TORN et les votes de la DAO sans connecter de portefeuille.

**[Comprendre les données de Tornado Cash ↗](https://tornadocash.vip/guides/fr/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)** · [Telegram](https://t.me/SBWBOT) · [@duyuesheng](https://t.me/duyuesheng)

## Centre de données Tornado Cash

Ce guide communautaire indépendant est non officiel. Les données publiques sont consultables sans connecter de portefeuille.

- Choisissez vos rubriques dans [Mon tableau de bord](https://tornadocash.vip/center/fr/dashboard/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide). Pour découvrir les commandes sur des données fictives, ouvrez [Mode découverte](https://tornadocash.vip/center/fr/demo/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide).
- Comparez [Cours du TORN](https://tornadocash.vip/center/fr/price/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide) et [Historique des réseaux](https://tornadocash.vip/center/fr/history/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide) sur les mêmes dates. Le cours seul ne permet pas d’expliquer une variation de l’activité.
- Vérifiez le numéro dans [Suivi des propositions](https://tornadocash.vip/center/fr/governance/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide) avant d’enregistrer l’échéance depuis [Calendrier des votes](https://tornadocash.vip/center/fr/calendar/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide). En cas de prolongation, modifiez votre agenda.
- Retrouvez les annonces dans [Actualités de la communauté](https://tornadocash.vip/center/fr/news/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide). Si les chiffres semblent anciens, consultez les retards et les rétablissements dans [État des services](https://tornadocash.vip/center/fr/status/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide).
- Dans [Vérifier un domaine](https://tornadocash.vip/center/fr/security/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide), saisissez uniquement le nom de domaine public. Dans [Répertoire des contrats](https://tornadocash.vip/center/fr/contracts/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide), comparez le réseau et l’adresse complète. Une correspondance ne garantit pas la sécurité.

### Interpréter les chiffres

Dans [Rapports du protocole](https://tornadocash.vip/center/fr/reports/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide), vérifiez les dates. Les périodes glissantes couvrent environ 1, 7 et 30 jours. Un relevé partiel peut être plus court. Une valeur absente reste inconnue.

Par exemple, un compteur cumulé qui passe de 1 200 à 1 218 indique 18 dépôts supplémentaires. Une personne peut effectuer plusieurs dépôts. Ces chiffres couvrent plusieurs interfaces du protocole et incluent des estimations des retraits. Ils ne permettent pas de compter les utilisateurs de ce site.

## [Rechercher une transaction](https://tornadocash.vip/tools/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)

Sélectionnez le réseau utilisé. Un reçu absent peut indiquer une transaction en attente ou une erreur de réseau. Vérifiez le numéro du bloc dans l’explorateur de ce réseau.

## [Volume des transferts de TORN](https://tornadocash.vip/monitor/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide#torn-flow)

A envoie 10 TORN à B, qui les transmet à C. Le volume cumulé atteint 20 TORN pour deux transferts. Le solde de B reste inchangé.

### Exemple pratique

| | A | B | C |
|---|---:|---:|---:|
| A → B | −10 | +10 | 0 |
| B → C | 0 | −10 | +10 |
| Δ TORN | −10 | 0 | +10 |

Ces deux transferts impliquent trois adresses. Une même personne peut contrôler les trois. Leur nombre ne permet donc pas de compter les utilisateurs du site.

## [Propositions de la DAO](https://tornadocash.vip/governance/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)

Après le vote, vérifiez le numéro de la proposition et la date limite. Cherchez ensuite la trace de son exécution. Une proposition adoptée peut encore être en attente.

## [Diagnostic](https://tornadocash.vip/diagnostics/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)

Si la courbe reste plate, vérifiez la dernière mise à jour et la hauteur de la chaîne avant de conclure à une absence d’activité.

> Guide communautaire indépendant. Ne partagez jamais votre phrase de récupération, votre clé privée ou votre Tornado Note.

## Pourquoi les totaux de deux tableaux de bord diffèrent-ils ?

Comparez le même réseau et la même période UTC. Les dernières 24 heures diffèrent du jour en cours. Vérifiez le dernier bloc synchronisé avant de conclure à une activité nulle.

[Historique par réseau ↗](https://tornadocash.vip/center/fr/history/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)
