# Persona — AIA-201

## Description

Persona est un agrégateur d'actualités personnalisé, piloté par IA et sans interface graphique. L'utilisateur interagit uniquement via un chatbot n8n, qui collecte son adresse e-mail, ses centres d'intérêt et la fréquence souhaitée, puis lui envoie une newsletter personnalisée (liens + résumés) à l'heure choisie.

Projet réalisé avec [n8n](https://n8n.io).

## Présentation

[Keynote du projet](https://gamma.app/docs/Persona-AI-Newsletter-Assistant-jmwt2l6dbqnt756?mode=present#card-0mpco6ur9yg4x71)

## Architecture

Le dossier `workflows/` contient 5 workflows n8n à importer :

| Fichier | Rôle |
|---|---|
| `persona_main_workflow.json` | Point d'entrée : déclencheur chatbot unique + agent IA, avec 6 tools (`check_account`, `login_account`, `register_account`, `update_interests`, `update_schedule`, `unsubscribe_account`) |
| `manage_account_subworkflow.json` | Toute la logique compte utilisateur : inscription, connexion, mise à jour, désabonnement, stockée dans une Data Table n8n |
| `verify_credentials_subworkflow.json` | Vérifie un couple email + PIN (haché) avant toute action sensible |
| `news_fetch_subworkflow.json` | Récupère des actualités sur plusieurs sources (Google News RSS par centre d'intérêt + BBC RSS), les filtre et les résume via IA |
| `newsletter_scheduler_workflow.json` | Déclencheur planifié (toutes les heures) qui envoie la newsletter par e-mail aux utilisateurs dont c'est le moment choisi |

## Mise en route

1. Installer et lancer n8n en local.
2. Créer une Data Table nommée `users` avec les colonnes : `email`, `interests`, `frequency_type`, `send_hour`, `send_weekday`, `pin_hash`, `subscribed`, `last_sent_at`.
3. Créer les credentials nécessaires : un compte Groq (`groqApi`) et un compte SMTP (`smtp`).
4. Importer les 5 workflows (dans n'importe quel ordre), puis dans chaque nœud faisant référence à un autre workflow (`Tool Workflow` / `Execute Workflow`), sélectionner le bon workflow importé.
5. Assigner les credentials Groq et SMTP aux nœuds correspondants.
6. Publier les workflows.

## Ce qui est couvert (socle obligatoire)

- [x] Déclencheur chatbot unique, fonctionne sans autre déclencheur
- [x] L'utilisateur peut demander une newsletter, donner ses centres d'intérêt, fournir son e-mail, choisir une fréquence/heure
- [x] Récupération d'actualités depuis plusieurs sources
- [x] Filtrage des actualités pertinentes par utilisateur (IA)
- [x] Envoi de newsletter (liens + résumés, HTML) à l'heure choisie
- [x] Authentification interne (email + PIN haché) protégeant les données des autres utilisateurs
- [x] RGPD de base : stockage minimal, désabonnement = suppression réelle des données
- [x] Protection contre les utilisateurs malveillants (pas d'action sensible sans PIN vérifié, résistance à l'injection de prompt)

## Pas encore fait (bonus "aller plus loin")

- [ ] Prompt personnalisé par utilisateur
- [ ] Offre payante
- [ ] Feedback sur une newsletter déjà reçue
- [ ] Profils publics référençables
- [ ] Publicités ciblées par annonceur
- [ ] Fact-checking croisé entre sources
- [ ] Autres formats de diffusion (blog, réseaux sociaux, imprimable)
- [ ] Autres endpoints réels (site web, Discord)
- [ ] Audit de sécurité formalisé / preuve de conformité RGPD complète
- [ ] Optimisation du temps d'exécution et des tokens
- [ ] RAG / serveurs MCP

## Auteurs

Mayssae Bentayeb, Teddy
