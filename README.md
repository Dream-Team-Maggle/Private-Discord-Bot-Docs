# Cogs — guide utilisateur (simplifié)

Ce document explique, de façon non technique, les cogs qui proposent des commandes dans le bot. Pour chaque cog : ce que la commande permet de faire, qui peut l'utiliser et un exemple rapide.

---

## Deadlock
- But : organiser un événement "6-stack" (ouvrir les inscriptions et suivre les joueurs).
- Commande principale : `/deadlock six_stack date heure`
- Qui peut l'utiliser : les organisateurs (le message mentionne un rôle configuré pour attirer l'attention).
- Ce que ça fait : publie un message d'inscription dans le thread dédié et affiche des boutons pour s'inscrire ou se désinscrire.
- Exemple rapide : lancer les inscriptions pour une date et une heure données.

---

## DLM
- But : gérer les duels de la Duel League (lancer, planifier, enregistrer les résultats).
- Commandes principales : `/dlm defier`, `/dlm planifier`, `/dlm resultat`
- Qui peut l'utiliser : membres disposant du rôle DLM (DUEL LEAGUE MAGGLE).
- Ce que ça fait : défier un joueur, proposer/valider une date et saisir le vainqueur. Le système notifie les joueurs concernés.
- Exemple rapide : défier un adversaire pour organiser un duel.

---

## Membre
- But : garder un message à jour qui liste les membres et les rôles du bureau.
- Commande principale : `/membre init_membres`
- Qui peut l'utiliser : administrateurs (rôle `ADMIN`).
- Ce que ça fait : crée le message public qui affiche les adhérents, la communauté et les personnes en période d'acclimatation ; il est mis à jour automatiquement quand les rôles changent.
- Exemple rapide : utiliser la commande pour initialiser le message récapitulatif.

---

## Showdown
- But : gérer la compétition Showdown (inscriptions, soumission de scores, affichage des classements, messages officiels).
- Commandes principales : `/showdown inscrire`, `/showdown desinscrire`, `/showdown saisir`, `/showdown classement`, `/showdown communication`, `/showdown admin_saisir`
- Qui peut l'utiliser : tous les participants peuvent s'inscrire et soumettre des preuves ; certaines actions (communication, correction de score) sont réservées aux organisateurs.
- Ce que ça fait : rejoignez ou quittez la compétition, envoyez une preuve de performance, consultez les classements et publiez des communications officielles si vous êtes organisateur.
- Exemple rapide : `/showdown inscrire` pour obtenir le rôle participant et être ajouté au classement.

---

## Toolbox
- But : outils pratiques pour la modération et l'administration (alerter un rôle, créer des catégories, récupérer un avatar).
- Commandes principales : `/bell`, `/create_category`, `/get_avatar`
- Qui peut l'utiliser : `/create_category` demande le rôle `ADMIN`; `/bell` doit être utilisé par des personnes avec permission d'alerter un rôle.
- Ce que ça fait : envoie un DM aux membres d'un rôle, crée une catégorie complète de salons/forums pour un jeu, ou donne l'URL d'un avatar.
- Exemple rapide : `/bell @Rôle "Ton message"` pour informer rapidement tous les membres d'un rôle.

---

## Tournoi & TournoiTerminer
- But : gérer l'ouverture et la fermeture des inscriptions aux tournois SLM.
- Commandes / actions : `!tournoi <données>` (publication depuis le canal bot) et `!tournoiTerminer` (clôture).
- Qui peut l'utiliser : ces actions sont déclenchées depuis le canal bot, typiquement par des administrateurs ou services internes.
- Ce que ça fait : publie les inscriptions avec boutons pour s'inscrire/se désinscrire, et retire le rôle participant quand le tournoi est terminé.
- Exemple rapide : le système envoie la commande interne et le bot publie automatiquement l'embed d'inscription.

---

Si vous voulez des fiches d'aide utilisateur pour un ou plusieurs cogs (fiches courtes par commande, exemples pas à pas et captures d'écran), dites-moi lesquels vous voulez en priorité.
