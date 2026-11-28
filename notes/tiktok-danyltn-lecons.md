# Leçons tirées du TikTok de @danyltn (IA & Automatisation)

Source : 105 vidéos de son profil (103 avec transcription), d'avril 2026 au 26 novembre 2026, plus trois vidéos épinglées de 2025.
Tout ce qui suit rapporte **ses affirmations**. Beaucoup de noms de skills et de commandes ne sont pas dits dans les vidéos : ils sont renvoyés à des guides Google Docs envoyés en message. Les liens ci-dessous sont ceux qu'il donne dans ses descriptions ; aucun n'a été testé.

## 1. Vue d'ensemble

- Environ **un tiers** des vidéos est directement applicable à Claude. Le reste est de l'actualité de modèles, de la découverte de dépôts GitHub avec des chiffres invérifiables, ou du contenu sponsorisé.
- **Rien sur le SEO, ni sur une méthode de prospection ou de vente de sites.** Sa valeur est du côté de Claude Code et du design de sites.
- Le détail utile (prompts, commandes d'installation) est presque toujours dans le guide Google Doc, pas dans la vidéo.

## 2. Bien utiliser Claude

- **Les quatre modes et leur enchaînement** : Chat pour réfléchir et cadrer l'offre, Design pour l'identité visuelle, Code pour construire le site ou l'application, Cowork pour agir sur les fichiers et les e-mails.
- **Routines** : automatisations décrites en langage naturel, exécutées dans le cloud, ordinateur éteint. Déclenchées par calendrier ou par événement (un lead entrant, une alerte).
- **Économiser des tokens** : ne pas envoyer de PDF ni de captures ; convertir en Markdown via Google Docs et donner le fichier texte.
- **Méthode du « canari »** : demander dans les instructions à être appelé par son prénom. Si le prénom disparaît, le contexte sature et des consignes sont oubliées. Indice, pas preuve.
- **Second cerveau Obsidian + Claude Code** : un coffre Obsidian ouvert dans Claude Code, un dossier « source-brute » pour les entrées, un dossier « wiki » structuré par Claude, un fichier `CLAUDE.md` avec les règles de gestion.
- **Créer son propre skill** : coller ses meilleures productions (présentations, polices, couleurs) dans une conversation, demander de « créer une compétence pour reproduire exactement le même style », tester, ajuster.
- **Skill « conseil »** contre la complaisance : cinq sous-agents (contradicteur, principes fondamentaux, expansionniste, outsider, exécutant), cinq relecteurs sur réponses anonymisées, un président qui tranche.

## 3. Claude Code : boucles, agents, tokens

- **Boucle plutôt que prompt** : une boucle trouve la tâche, exécute, vérifie, mémorise, recommence. Cinq briques : automatisations, worktrees (un agent par branche), skills, connecteurs MCP, sous-agents. Règle : l'agent qui code ne se relit pas lui-même.
- **Boucle à trois fichiers** : un fichier de travail que l'IA modifie, un fichier d'évaluation qu'elle ne touche pas (sinon elle triche sur les métriques), un fichier de consignes qu'elle ne touche pas.
- **Sept types d'agents** : agent outil, agent à skill, agents en chaîne, agents en parallèle, routeur, humain dans la boucle (argent, clients), orchestrateur.
- **Moins de tokens** : un plugin qui force le code minimal, un qui cartographie le projet pour éviter de relire les fichiers, un qui résume les sorties du terminal.
- **Comprendre une application codée par IA** : un dépôt qui produit une carte interactive, répond à « qu'est-ce qui casse si je change ce bouton ? » et liste les failles possibles. Il précise que ce n'est pas un audit de sécurité.
- **Sécurité des skills** : un skill est un fichier texte qui peut cacher une consigne malveillante (vol de clés API). Éviter les bibliothèques peu connues, passer un scanner avant d'installer.
- **PRD avant de coder** : faire rédiger le cahier des charges produit par Claude avant de lancer la construction.

## 4. Création de sites et design

- **Pourquoi les sites faits par IA se ressemblent** : fond beige, gros titre avec un mot en italique, deux boutons arrondis. L'IA « ressort la moyenne de ce qu'elle a vu ».
- **Trois ajouts à Claude Code** pour en sortir :
  1. Des skills de design (ceux d'Emil Kowalski, « Impeccable ») : règles de typographie, d'espacement, d'animation.
  2. Le skill « Taste » : références visuelles et direction artistique cohérente.
  3. Les MCP Figma (partir de références) et Playwright (tester dans un navigateur). Boucle visée : créer, visualiser, tester, corriger.
- **Audit visuel** avec le skill `apple-design` : espacements décalés, tailles de texte, alignements.
- **Finir un site** : Motion Primitive (animations), Haikei (fonds SVG), Watermelon UI (composants).
- **Site avec animation au scroll** : joindre une vidéo générée qui sert d'animation, plus l'URL d'un site de référence.
- **Produit 3D sur un site** : photo → Meshy (modèle 3D) → export GLB → Claude Code. Contenu sponsorisé.
- **Conformité avant mise en ligne**, cinq points à faire auditer : polices Google hébergées chez soi, enregistrement de session soumis à accord, accord parental sous 15 ans, e-mails avec adresse postale et désinscription, résiliation en trois clics.

## 5. Pistes pour la prospection (indirectes)

- **Collecte de données** : ScrapeGraph AI, Agent Reach, Scrapling MCP. Il rappelle de respecter les conditions d'utilisation des sites.
- **Connecteur Vibe Prospecting** : décrire la cible, obtenir une liste de contacts.
- **LinkedIn piloté par Claude** : onze skills (posts, commentaires, réécriture du profil), rien n'est publié sans validation.
- **CRM open source Twenty**, utilisable avec Claude Code.
- **Routines sur leads entrants** et **Cowork pour les e-mails aux prospects**.
- **Plugin Claude pour petites entreprises** : plus de quinze workflows (relances de factures, rapports, prospects). Il suggère de revendre son installation à des artisans et commerces locaux.

## 6. Ressources citées (liens donnés par lui, non testés)

| Ressource | Lien | Usage |
|---|---|---|
| Skill apple-design | https://github.com/emilkowalski/skills/tree/main/skills/apple-design | Audit et finition visuelle |
| ecc | https://github.com/affaan-m/ecc | Agents, skills et commandes pour Claude Code |
| Ruflo | https://github.com/ruvnet/ruflo | Orchestration multi-agents |
| i-have-adhd | https://github.com/ayghri/i-have-adhd | Réponses courtes et structurées |
| Paperasse | https://github.com/romainsimon/paperasse | Skills français : comptabilité, fiscalité, notaire |
| public-apis | https://github.com/public-apis/public-apis | Catalogue d'API à brancher |
| Hyperframes | https://hyperframes.heygen.com | Motion design |
| Palmier | https://github.com/palmier-io/palmier-pro | Éditeur vidéo piloté par MCP |
| motion.so | https://motion.so/?settings=mcp | Motion design depuis Claude |
| Plugin petites entreprises | https://claude.com/solutions/small-business | Workflows pour TPE |
| Formation Anthropic TPE | https://anthropic.skilljar.com/ai-fluency-for-small-businesses | Cours gratuit |
| Marketplace de boucles | https://loops.elorm.xyz/ | Boucles prêtes à l'emploi |

## 7. À vérifier ou à éviter

- **Détournement de quotas gratuits** : ses « Claude Code sans tokens » sont des proxys vers d'autres modèles via des quotas d'essai. Qualité non démontrée, et cela peut enfreindre les conditions des fournisseurs.
- **Chiffres de performance** (70 % de tokens en moins, 335 lignes contre 10, « 1 skill sur 20 malveillant ») : repris des auteurs des outils, sans source indépendante.
- **Nombres d'étoiles GitHub** : parfois incohérents d'une vidéo à l'autre.
- **Montants juridiques** de la vidéo conformité : à contrôler avant de les reprendre.
- **Automatisation de LinkedIn et scraping** : risque vis-à-vis des règles des plateformes, peu ou pas évoqué.
- **Valeurs annoncées** (« site à plus de 10 000 € », « opportunité à 5 000 €/mois ») : arguments d'accroche.
- **Skills tiers** : il le dit lui-même, lire un skill avant de l'installer.
- **Partenariats** : Pollo AI, Meshy, CapCut, Emergent, Gamma, BrowserAct, Notta, MSI et d'autres apparaissent avec codes promo ou liens affiliés.

## 8. Vidéos à revoir en priorité

| Sujet | Lien |
|---|---|
| Trois ajouts pour des sites pros (skills design, Figma, Playwright) | https://www.tiktok.com/@danyltn/video/7698024258957511968 |
| Trois skills contre le « look IA » | https://www.tiktok.com/@danyltn/video/7711035888066776352 |
| Quatre outils pour finir un site | https://www.tiktok.com/@danyltn/video/7682818781088927008 |
| Cinq pièges juridiques d'un site | https://www.tiktok.com/@danyltn/video/7706206167202123040 |
| Les quatre modes de Claude | https://www.tiktok.com/@danyltn/video/7648677638818516256 |
| Routines | https://www.tiktok.com/@danyltn/video/7642357162731228448 |
| Boucle à trois fichiers | https://www.tiktok.com/@danyltn/video/7677635309072305441 |
| Cinq briques du loop engineering | https://www.tiktok.com/@danyltn/video/7661697091277835552 |
| Sept types d'agents | https://www.tiktok.com/@danyltn/video/7708795726326811937 |
| Trois plugins anti-tokens | https://www.tiktok.com/@danyltn/video/7711774273022479649 |
| Second cerveau Obsidian + Claude Code | https://www.tiktok.com/@danyltn/video/7634186887749438742 |
| Créer un skill de branding | https://www.tiktok.com/@danyltn/video/7640905889184042272 |
