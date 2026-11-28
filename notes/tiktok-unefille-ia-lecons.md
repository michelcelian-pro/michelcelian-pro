# Leçons tirées du TikTok de @unefille.ia (Actu & Tutos IA)

Source : 161 vidéos de son profil (160 avec transcription), de mai au 27 novembre 2026, plus quelques vidéos épinglées plus anciennes.
Tout ce qui suit rapporte **ses affirmations**. Les liens sont ceux qu'elle donne dans ses descriptions ; aucun n'a été testé. Beaucoup d'outils sont montrés à l'écran sans être nommés, donc absents des transcriptions.

## 1. Vue d'ensemble

- Compte **grand public** : vidéos de 20 à 50 secondes, une par jour.
- **Environ 20 %** des vidéos concernent directement Claude ou la création de sites. Le reste : actualité IA, astuces image et vidéo, vie privée, contenu sponsorisé.
- **Rien sur le SEO, la prospection ou la vente de sites.**
- Point fort : elle écrit souvent le prompt complet et le nom du dépôt dans la description, ce que Danyl ne fait pas.
- Elle ne vend pas de formation ; elle renvoie vers des ressources gratuites en bio et déclare ses collaborations commerciales.

## 2. Démarrer avec Claude

- **Trois réglages de départ** : activer la mémoire (et importer celle de ChatGPT), créer un projet avec ses propres instructions, connecter ses outils en surveillant les données partagées.
- **Parcours en cinq jours** : installer l'application de bureau, expliquer qui on est et comment on veut les réponses, activer la mémoire, connecter agenda et mails, écrire une première consigne réutilisable (une skill), créer un premier outil avec Claude Code.
- **Confidentialité** : les conversations partagées peuvent être indexées ; vérifier Paramètres > Confidentialité > conversations et artefacts partagés.
- **« Tu es un expert »** : utile pour le ton et le style, à éviter quand on cherche des connaissances précises.
- **Personnaliser** ce qu'on trouve plutôt que tout installer tel quel.

Prompt premier outil Claude Code :
> Je débute totalement avec Claude Code et je n'ai jamais codé. Ne fais rien tout de suite : je veux qu'on crée ensemble mon premier petit outil, étape par étape. D'abord, pose-moi 3 ou 4 questions simples pour comprendre une tâche répétitive de mon quotidien qu'on pourrait automatiser. Ensuite, propose-moi UNE idée d'outil simple et vraiment utile, et explique-moi en français clair ce qu'il fera, sans jargon. Quand je valide, construis-le pour moi. Explique chaque étape en une phrase. Si tu dois lancer une commande, dis-moi à quoi elle sert avant. À la fin, montre-moi comment lancer mon outil, et vérifie avec moi qu'il fonctionne.

## 3. Tâches programmées et connecteurs

- **Présentation depuis un e-mail** : Cowork > Personnaliser > Connecteurs, activer Gmail et Gamma, demander une présentation à partir du dernier mail reçu.
- **Cinq automatisations** : tri de la boîte mail, tri des fichiers, carnet de bord du soir, veille secteur, brief avant réunion.

Prompt tri des mails :
> Trie mes mails Gmail non lus des dernières 24h en 4 catégories : URGENT (répondre aujourd'hui), À RÉPONDRE (2-3 jours), INFO, BRUIT. Juge l'urgence sur les conséquences si je ne réponds pas, pas sur le mot "urgent". Pour les URGENT et À RÉPONDRE, rédige un brouillon Gmail dans mon style (concis, chaleureux, direct). N'envoie jamais. Pas de brouillon si le mail touche à l'argent, un contrat, du juridique ou un refus difficile : indique juste la décision à prendre.

Prompt veille quotidienne (Programmer > Nouvelle tâche) :
> Chaque matin, recherche sur le web les actualités les plus importantes des dernières 24h sur le sujet suivant : [VOTRE SUJET]. Sélectionne les 5 informations les plus marquantes, avec pour chacune : un titre clair, un résumé de 2-3 phrases, et la source.

## 4. Skills

- **Définition** : un ensemble d'instructions (règles, contexte, format attendu) que Claude applique automatiquement. Le plus efficace reste de créer la sienne.
- **Choisir une skill** : l'annuaire skills.sh affiche des audits de sécurité, à lire avant d'installer.
- **Design de sites**, trois skills gratuites : celles d'Emil Kowalski (détails et animations), Impeccable (vocabulaire de designer, erreurs typiques des sites faits par IA), Taste (direction artistique, vraies photos, test dans le navigateur).
- **Signes d'un site « fait par IA »** : police basique, effet néon, dégradé, thème sombre.
- **founder-skill** : teste une idée d'offre avec un comité, une analyse des reproches faits aux concurrents et un panel d'acheteurs simulés. Commencer avec 5 acheteurs pour économiser les tokens.
- **arena-skill** : fait s'affronter jusqu'à 100 réponses au même prompt ; version `--quick` à 16. Très gourmand.
- **hiring-panel-skill** : sept relecteurs simulés pour un CV.

## 5. Écrire sans « style IA »

Quinze signes qu'elle liste : tiret long, question rhétorique suivie de sa réponse, « pas X, mais Y », règle de trois, autorité vague, analogie plaquée, faux suspense, métaphore répétée, fin inspirante, positivité constante, anaphores, verbes gonflés, mots-tics, phrases toutes faites, URL contenant `utm_source=chatgpt.com`.

Son prompt relecteur demande de supprimer ces tournures et d'ajouter des marqueurs humains (chiffre précis, nom propre, parenthèse d'opinion, phrase commençant par Et ou Mais), sans rien inventer. Utile pour les textes de sites et les e-mails de prospection.

## 6. Création de sites et pistes commerciales

- **Outils sans code cités** : Claude Code, Emergent, Lovable, Bolt, Runable.
- **Audit de compte comme offre** (avec Runable) : repérer un professionnel peu visible sur Instagram, faire analyser son compte et ses concurrents, obtenir un calendrier de contenus et un site personnalisé à lui présenter. Même logique que la maquette gratuite de Mélik.
- **Mise en garde** : l'IA sert à prototyper ; se faire accompagner par un développeur avant de monétiser.
- **Référencement** : Google prépare une recherche par agents IA ; ceux qui vivent du trafic devront adapter leur stratégie.
- **Astuces GitHub** : remplacer `github` par `gitingest` dans l'URL d'un dépôt pour un format lisible par une IA, ou par `gitdiagram` pour un diagramme.

## 7. Ressources pour se former (gratuites)

| Ressource | Où | Contenu |
|---|---|---|
| Anthropic Academy | à chercher par nom | Cours officiels, dont Claude Code (MCP, automatisations), avec certificat |
| Chaîne YouTube d'Anthropic | onglet Playlists | Du débutant à l'avancé, français disponible |
| Cas d'usage Claude | https://claude.com/resources/use-cases | Guides pas à pas par secteur |
| « Le guide ultime de Claude AI pour débutants » | YouTube, Metics Media | 1 h |
| « Formation complète Claude Cowork » | YouTube, Jack Roberts | 1 h 05 |
| « Comment je lancerais un business avec Claude Code en 2026 » | YouTube, Ishan Sharma | 1 h 40 |
| skills.sh | skills.sh | Annuaire de skills avec audits |

Dépôts cités : `github.com/emilkowalski/skills`, `github.com/pbakaus/impeccable`, `github.com/Leonxlnx/taste-skill`, `github.com/Jakeschincariol/founder-skill`.

## 8. À vérifier ou à relativiser

- **« Codes » de prompt** (truthmode, L99, Ghost, /decisionmatrix…) : ce ne sont pas des commandes officielles, seulement des mots que le modèle interprète.
- **Actualité** : plusieurs sujets sont présentés sans source ou avec des théories (suspension de modèles, démissions, piratages). Elle le dit parfois elle-même.
- **Chiffres** : « 600 000 skills », « 50 000 étoiles », « site à 10 000 € », startup à 270 000 $ par mois.
- **Skills et connecteurs « gratuits »** : dépend de l'offre en cours.
- **Outils sponsorisés** : Gamma, Emergent, Runable, Arcads, MiniMax, Pollo AI, Plaud, CapCut.
- **Skills tiers** : lire avant d'installer.

## 9. Vidéos à revoir en priorité

| Sujet | Lien |
|---|---|
| Trois skills de design pour sites | https://www.tiktok.com/@unefille.ia/video/7704623879007833377 |
| Éviter le rendu « vibe codé » (noms à l'écran) | https://www.tiktok.com/@unefille.ia/video/7656938932474481953 |
| founder-skill : tester une offre | https://www.tiktok.com/@unefille.ia/video/7709544680354090273 |
| Audit de compte et site pour un professionnel | https://www.tiktok.com/@unefille.ia/video/7692019513478368545 |
| Parcours cinq jours et prompt Claude Code | https://www.tiktok.com/@unefille.ia/video/7662828291765620001 |
| Cinq automatisations avec prompts | https://www.tiktok.com/@unefille.ia/video/7678281817283235105 |
| Cinq réglages Claude | https://www.tiktok.com/@unefille.ia/video/7679729630831463712 |
| Trois réglages de départ | https://www.tiktok.com/@unefille.ia/video/7622428975373110550 |
| Choisir une skill sur skills.sh | https://www.tiktok.com/@unefille.ia/video/7654335086287981856 |
| Cours officiel Claude Code | https://www.tiktok.com/@unefille.ia/video/7655630742617214241 |
| Trois formations YouTube gratuites | https://www.tiktok.com/@unefille.ia/video/7695799270544313633 |
