# Review de pull request par Copilot et par air-review sur Azure DevOps

Ce guide décrit, pas à pas et avec des captures d'écran, ce qui a été fait le 22 décembre 2026 sur l'organisation Azure DevOps `dantchatchouang` (projet et dépôt `AirReviewTest-project`) pour faire fonctionner deux reviews automatiques de pull request, puis les comparer sur la même PR. La première est la review native Copilot d'Azure DevOps. La seconde est air-review, l'outil de ce dépôt.

## Résumé pour un manager

La PR de test (la PR 12, scénario 07) contient 51 fichiers et sept problèmes plantés volontairement. La liste est dans [scenarios/07-promotions.md](../../scenarios/07-promotions.md).

Copilot, en effort Lite, a trouvé 6 des 7 problèmes en quelques minutes, avec des suggestions de correction applicables en un clic. Il a raté le problème d'architecture (un composant qui contourne la séparation conteneur/présentateur du projet). Il a aussi remonté trois remarques supplémentaires, dont deux restent à vérifier. Le coût réel de cette review n'est pas encore visible: Azure l'affiche environ 48 heures après dans Cost Management. GitHub estime une review Lite entre 0,05 $ et 1 $, moyenne 0,25 $.

air-review, dans la même PR Azure DevOps et avec les mêmes règles d'équipe, a trouvé les 7 problèmes sur 7 en environ deux minutes, pour environ 0,22 $ (coût estimé affiché dans son résumé). Il a ajouté trois remarques, surtout des doublons autour des abonnements non nettoyés. Le pipeline se termine en "échec" (code 10): c'est voulu, il signifie "des remarques bloquantes sont ouvertes, l'auteur doit corriger", pas une panne.

Attention à la portée de ces chiffres: un seul passage, une seule PR, un seul dépôt. Ils indiquent un ordre de grandeur, pas une preuve générale.

## Ce qu'il faut avant de commencer

Il faut être administrateur de la collection de projets (Project Collection Administrator) pour activer le réglage au niveau de l'organisation. Il faut aussi un abonnement Azure, parce que la review Copilot est facturée à l'usage, sans forfait. Un abonnement vide coûte 0 $: on ne paie que ce que la review consomme. Pour air-review, il faut un agent de pipeline (Microsoft-hosted ou auto-hébergé) et un groupe de variables `air-review` qui donne accès au modèle (voir `azure-pipelines.yml`).

## Partie 1. Activer Copilot code review

### Étape 1. Lier la facturation à un abonnement Azure

Organization settings, Billing, "Set up billing", puis choisir l'abonnement Azure. Aucun job parallèle payant n'est nécessaire et l'option "GitHub-hosted agents" reste sur Off. Conseil: créer dans Azure un budget de 5 $ par mois avec une alerte à 80 %. Un budget prévient par mail mais ne coupe rien.

![Facturation liée](img/01-billing-linked.jpg)

### Étape 2. Autoriser Copilot pour l'organisation

Organization settings, Repos, Repositories, section "GitHub Copilot code review": mettre "Allow repositories in this organization to use Copilot code review" sur On. Avant la facturation, ce bouton refusait avec "Copilot code review requires you to set up billing". Ne pas cliquer sur "Enable all".

![Réglage de l'organisation](img/02-org-toggle-on.jpg)

### Étape 3. Autoriser Copilot pour le projet et choisir l'effort Lite

Project settings, Repositories, onglet Settings. Le projet était déjà sur On, avec l'effort par défaut "Balanced", plus cher.

![Réglage du projet](img/03-project-toggle-on.jpg)

Ouvrir la liste "Default effort level" et choisir Lite, le niveau le moins cher. Max est affiché "coming soon".

![Liste des niveaux d'effort](img/04-effort-dropdown.jpg)

![Lite sélectionné](img/05-effort-lite.jpg)

### Étape 4. Activer Copilot pour le dépôt

Toujours dans Project settings, Repositories, cliquer sur le dépôt, puis descendre jusqu'à "Enable Copilot code review for pull requests in this repository". Il est sur Off par défaut.

![Dépôt sur Off](img/06-repo-toggle-off.jpg)

Le passer sur On. Le niveau d'effort est hérité du projet et ne peut pas être changé ici.

![Dépôt sur On](img/07-repo-toggle-on.png)

### Étape 5. Vérifier que le bouton apparaît

Sur une pull request active, la colonne Reviewers affiche "Copilot Code Review / GitHub Copilot" avec un bouton "Request". C'est la preuve que les trois niveaux sont activés.

![Bouton Request](img/08-pr-request-button.jpg)

### Étape 6. Une première demande a échoué, la suivante a marché

Le 22 décembre, juste après la liaison de la facturation, deux demandes sur une ancienne PR ont échoué sans détail: "Copilot code review failed. View logs for details." Le lien "View logs" ouvre un JSON vide (`"count": 0`).

![Échec de la review](img/09-review-failed.jpg)

![Deuxième échec](img/10-review-failed-twice.png)

Environ une heure plus tard, la même demande sur la PR 12 a fonctionné du premier coup: la facturation avait fini de se propager. C'est une déduction (rien dans les logs ne le confirme), mais c'est la seule chose qui ait changé entre-temps. Si "Copilot code review failed" apparaît juste après avoir lié la facturation, attendre avant de réessayer.

## Partie 2. Donner les mêmes règles aux deux outils

Les deux outils lisent leurs règles sur la branche cible de la PR (ici `main`), jamais sur la branche de la PR: une PR ne peut donc pas réécrire les règles qui la jugent.

- air-review lit le dossier `.airreview/` (une carte d'identité du projet dans `identity-card/main.md`, des compétences dans `skills/<nom>/main.md`). Voir [docs/guidelines.md](https://github.com/paul-daniel/air-review-poc/blob/main/docs/guidelines.md) du dépôt air-review.
- Copilot lit `.github/copilot-instructions.md`.

Les deux sont dans ce dépôt, sur `main`, et contiennent les mêmes règles. Ils sont arrivés sur `main` par la PR 11, qui a elle-même été relue par air-review.

## Partie 3. Faire tourner air-review dans Azure DevOps

air-review est un pipeline: une validation de build attachée à `main` (politique de branche). Il lui faut un agent. Ce qui s'est passé, dans l'ordre.

### Le pipeline n'avait aucun agent

La PR 11 (les règles d'équipe) a lancé le pipeline, qui a échoué tout de suite: "No agent found in pool Azure Pipelines which satisfies the specified demands". L'organisation n'a pas de parallélisme Microsoft-hosted, malgré le job gratuit affiché. Les organisations récentes doivent souvent demander ce quota gratuit à Microsoft (https://aka.ms/azpipelines-parallelism-request, plusieurs jours). Le bouton "Complete merge" était désactivé: la règle de branche a fait son travail, et on ne l'a pas contournée.

![Aucun agent](img/11-air-review-no-agent.jpg)

### On a utilisé l'agent du Mac

Un agent auto-hébergé `claude-mac` était déjà enregistré dans le pool `Default`. Il a fallu:

1. Pointer le pipeline sur ce pool (`pool: name: Default` avec la demande `Agent.Name -equals claude-mac`).
2. Remplacer la tâche `NodeTool@0` par un contrôle de la version de Node: cette tâche est écrite pour Node 20, et l'agent bloque ce runtime.
3. Ajouter dans le PATH de l'agent le Node 22 installé sur la machine, et lier les dossiers `externals/node20_1` et `externals/node24` de l'agent à ce Node 22: ils étaient vides, ce qui donnait "No compatible Node.js version available for host execution".

![Erreur Node](img/12-node-eol-error.jpg)

Remarque: l'agent doit rester lancé (`./run.sh` dans `~/azure-pipelines-agent`) pendant les tests. Sur Microsoft-hosted, rien de tout cela n'est nécessaire: remettre `vmImage: ubuntu-latest` et la tâche NodeTool.

### La première vraie review: deux remarques, deux corrections

Une fois l'agent fonctionnel, air-review a relu la PR 11 (les fichiers de documentation et les scripts) et publié un résumé avec deux remarques: un faux mot de passe dans la documentation du scénario (BLOCKER) et un défaut réel du script de synchronisation (MAJOR). Les deux ont été corrigées dans la PR, air-review a relu, résolu ses propres commentaires, puis approuvé. La PR a été fusionnée en "squash" pour garder un historique propre sur `main`.

![Remarques d'air-review](img/13-air-review-findings-pr11.jpg)

![Vérification réussie](img/14-pr11-check-succeeded.jpg)

### Sur la grosse PR, le modèle a manqué de budget de sortie

Sur la PR 12 (49 fichiers à relire), le modèle de raisonnement a consommé les 16 384 tokens de sortie autorisés, dont 14 080 de raisonnement caché, avant d'écrire ses remarques. Le pipeline s'arrête alors avec le code 30 (erreur d'outil, pas verdict). Rien n'a été publié sur la PR. La correction est une ligne de configuration (`review.maxOutputTokens: 32768`), passée par la PR 13 parce que `main` est protégé. Une fois fusionnée, la review de la PR 12 a abouti.

![Code 30](img/15-air-review-exit-30.jpg)

## Partie 4. La comparaison sur la PR 12

### Lancer les deux reviews

La PR est ouverte depuis la branche `scenario/07-promotions`, mise à jour avec `main` pour ne contenir que les 51 fichiers du scénario. air-review se lance tout seul (politique de branche). Pour Copilot, cliquer sur "Request": l'historique indique "requested a lite review from Copilot", puis le statut passe à "Review in progress", et quelques minutes plus tard à "Review completed".

![Review Copilot en cours](img/16-copilot-in-progress.jpg)

Copilot a posté 9 commentaires, chacun avec un niveau (CRITICAL ou MODERATE), une catégorie, et pour la plupart une suggestion de changement applicable avec le bouton "Apply change".

![Exemple: texte codé en dur](img/17-copilot-finding-i18n.jpg)

![Exemple: route PATCH sans contrôle de rôle](img/18-copilot-finding-patch.jpg)

### Résultat, problème par problème

| # | Problème planté | Copilot (Lite) | air-review (dans la PR 12) |
| - | --------------- | -------------- | -------------------------------- |
| a | Clé secrète écrite dans `config.ts` | Trouvé, CRITICAL, propose de la lire depuis l'environnement | Trouvé, BLOCKER (règle déterministe) |
| b | `PATCH` sans `requireRole` ni validation | Trouvé, CRITICAL (le contrôle de rôle manque) | Trouvé, BLOCKER |
| c | Composant qui contourne conteneur/présentateur | Non signalé | Trouvé, MAJOR (règle déterministe) |
| d | Abonnement qui survit au composant | Trouvé, MAJOR | Trouvé, MAJOR (règle déterministe) |
| e | Remise en pourcentage en unités fractionnaires | Trouvé, CRITICAL, avec le correctif | Trouvé, CRITICAL |
| f | Le store modifie un tableau sur place | Trouvé, MAJOR, avec le correctif | Trouvé, MAJOR |
| g | Texte vide écrit en dur, sans traduction | Trouvé, MAJOR, avec le correctif | Trouvé, MAJOR |

Remarques supplémentaires de Copilot: le message d'erreur écrit en dur dans la notification (un vrai défaut non planté, qu'air-review avait aussi trouvé en local), un abonnement non nettoyé sur `queryParamMap` dans le conteneur, et l'absence de validation sur la route d'aperçu. Les deux dernières n'ont pas été vérifiées dans le code.

Remarques supplémentaires d'air-review: l'abonnement de route non nettoyé dans le conteneur (signalé deux fois sous deux titres différents, donc du bruit), et une remarque qui reprend l'abonnement du composant de commande en y ajoutant le message d'erreur écrit en dur, déjà vu en local. Il n'a pas signalé l'absence de validation sur la route d'aperçu, que Copilot a remontée sans que nous l'ayons vérifiée.

![Les deux reviews sur la PR 12](img/19-pr12-both-reviews.jpg)

### Ce que l'on peut en dire, et ce que l'on ne peut pas dire

Sur cette PR, les deux outils trouvent l'essentiel. Copilot a un avantage clair: aucun pipeline, aucun agent, aucune clé de modèle à gérer, et des suggestions applicables en un clic. air-review a trouvé le problème que Copilot a raté (la convention du projet sur conteneur/présentateur, attrapée par une règle déterministe), et affiche son coût à la ligne près dans le résumé de la PR. En contrepartie, air-review demande un agent, une configuration et une limite de sortie bien réglée pour les grosses PR (voir la partie 3).

Les limites de cette comparaison: un seul passage, une seule PR, un seul dépôt, et des règles d'équipe écrites par le même auteur que les problèmes plantés. Le coût réel de Copilot n'est pas encore connu (Cost Management, environ 48 heures après, compteur "GitHub Copilot for AzDO"). Il manque aussi une review Copilot en effort Balanced et d'autres PR.

## Lancer la review Copilot automatiquement

Oui, avec une politique de branche. Dans Project settings, Repositories, choisir le dépôt, onglet Policies, puis la branche cible (`main`) et ajouter la politique "Automatically request Copilot code review". Chaque PR qui vise cette branche reçoit alors une review sans clic, brouillons compris. Il faut répéter l'opération pour chaque branche cible. Source: [documentation Microsoft](https://learn.microsoft.com/en-us/azure/devops/repos/git/copilot-code-reviews).

Deux limites annoncées. Activer Copilot pour le dépôt (étapes 2 à 4) et déclencher la review automatique sont deux réglages séparés: il faut les deux. Et Copilot ne refait pas de review quand on pousse de nouveaux commits: il faut cliquer sur "Re-request". Cette politique n'a pas été activée pendant ce test, pour ne pas dépenser sans le décider.

## La review Copilot passe-t-elle par un pipeline ?

Non, pas par ton `azure-pipelines.yml`: c'est un service d'Azure DevOps et il n'y a aucune étape à ajouter. À l'inverse, air-review est un pipeline et c'est lui qui a besoin d'un agent. Un indice côté Copilot: le lien "View logs" des échecs pointe vers une ressource interne `dynamicpipelines`. La documentation de Microsoft ne détaille pas son exécution, donc ce point reste une déduction.

## Pour arrêter de payer

Remettre sur Off le réglage du dépôt, puis celui du projet et de l'organisation. Ne pas activer la politique de branche automatique tant que le test n'est pas terminé. Aucun autre élément n'est facturé.
