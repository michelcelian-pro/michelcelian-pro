# Leçons tirées du TikTok de @meliknakhla (Tonton Mélik)

Source : 183 vidéos de son profil, lues via leur transcription automatique complète.
Période couverte : du 11 septembre au 27 novembre 2026 (plus une vidéo épinglée de juin).
Les chiffres et règles ci-dessous sont **ses affirmations**, pas des faits vérifiés : voir la section « À vérifier avant d'appliquer ».

## 1. Sa doctrine en six idées

1. **Niche ou monoproduit, jamais généraliste.** Une boutique généraliste est impossible à référencer et demande un budget énorme.
2. **SEO d'abord, Google Ads en relais, Meta seulement pour la notoriété.** Sur Google Search on sait qui voit l'annonce ; le trafic pub tombe à zéro quand on coupe le budget, pas le SEO. Un site qui vit du SEO se revend mieux (Flippa).
3. **Produits chers.** Viser 100 à 200 € de marge par vente ; sur Google Search le prix n'est pas un frein, l'internaute arrive avec son besoin.
4. **L'IA exécute, tu valides.** Claude ou ChatGPT pilotent Chrome, Shopify, Google Ads et Meta Ads, et s'arrêtent avant de publier.
5. **Toujours sur un thème dupliqué**, jamais sur le thème en ligne.
6. **Services B2B locaux = revenu récurrent** (sites vitrines, blog, avis Google, community management), payés par prélèvement.

## 2. SEO et visibilité dans les IA

- **Cluster de contenu** : une vingtaine d'articles sur une même thématique, tous maillés entre eux, le principal pointant vers le mot-clé cible. C'est aussi ce qui fait citer le site par ChatGPT (il cite une commande B2B de 2 400 € venue de ChatGPT, visible dans l'onglet « Agentique » de Shopify).
- **Structure d'un article** : sommaire, chapeau, au moins 5 paragraphes, conclusion, FAQ de 7 à 8 questions, balisage Hn, 2 à 4 liens internes sur ancre mot-clé, 1 à 2 liens externes. Longueur : 1 500 à 2 500 mots.
- **Rythme** : 1 article tous les 2 à 4 jours au départ, puis accélérer une fois l'indexation vérifiée dans Google Search Console. Pas 5 à 10 par jour.
- **Bases Shopify** : mots-clés dans le meta title, la meta description et l'URL (bloc « Aperçu sur les moteurs de recherche ») ; soumettre `/sitemap.xml` dans Search Console.
- **Mots-clés sans budget** : Google Keyword Planner, exporter la liste, la donner à l'IA pour en sortir les 10 à 15 meilleurs. Semrush en version payante, surtout pour analyser les concurrents.
- **Backlinks** : il dit n'en acheter aucun sur ses 20 derniers sites.

Prompt blog automatisé (V2) :
> Je veux que tu te mettes expert en référencement naturel et tu maîtrises à la perfection la rédaction web dans la niche des [niche]. Ta mission va être de rédiger les 90 prochains articles de blog de 1 500 mots avec une intro, une conclusion, 5 paragraphes, une FAQ, en respectant un cocon sémantique parfait que tu vas créer. Je veux que tu les crées, que tu les rédiges et que tu les programmes sur ma boutique Shopify à hauteur de 1 article tous les 2 jours. Je veux que tu mettes en place un maillage interne extrêmement poussé.

Prompt audit SEO (V70) :
> Agis comme le meilleur expert en référencement naturel. Tu maîtrises l'ensemble des audits SEO et tu sais réaliser un audit sur mesure, précis et minutieux sur l'ensemble des boutiques Shopify. Voici ma boutique [lien]. Je veux que tu analyses en détail l'entièreté de ma boutique, que tu me fasses l'audit le plus complet possible, que tu me dises l'ensemble des points à corriger et, si tu peux le faire, fais-le à ma place.

## 3. Google Ads

- **Méthode Search** (V42) : mot-clé principal dans Keyword Planner → liste triée par l'IA → mots-clés en exact `[crochets]` et expression `"guillemets"` → tag de conversion installé → enchères « maximiser les conversions » → attendre 5 à 7 jours d'apprentissage avant de juger.
- **Majuscule à chaque mot** dans les titres et descriptions pour le CTR.
- **Extension de promotion** : mettre l'offre dans le composant Promotion plutôt que dans la description.
- **Merchant Center suspendu** : vérifier mentions légales, CGV, confidentialité, e-mail au nom de domaine (pas Gmail), supprimer les faux avis.
- **Campagne créée par Claude** (V80, V85, V115) : application Claude sur l'ordinateur + connecteur Semrush, Google Ads ouvert dans Chrome. Claude fait l'étude de mots-clés, crée Search, Performance Max et Display, pose le suivi de conversion et s'arrête avant « Publier ».

Prompt création de campagne (V80) :
> Je suis [activité]. Je veux créer la meilleure publicité Google Ads ou Meta Ads pour faire connaître [mon commerce] autour de chez moi, j'habite à [ville]. Je veux que tu me crées la publicité de A à Z avec les meilleures performances possibles, je te laisse carte blanche, et je veux aussi que tu installes les éléments de conversion sur mon site internet afin de suivre le trafic que tu vas m'apporter et ensuite pouvoir faire des actions potentielles de retargeting. As-tu bien compris la mission ?

Prompt audit Google Ads (V30) :
> Tu es un expert en audit de publicité Google Ads. Ta mission est d'auditer l'entièreté de ma campagne afin de me dire tous les points forts, les points faibles et ce que je dois optimiser. Tu dois me dire exactement les éléments dont tu as besoin et où je peux les trouver, je te les enverrai ensuite pour que tu me fasses un audit complet avec les meilleures préconisations.

## 4. Meta Ads et commerce local

- **Notoriété locale** : 5 à 10 €/jour, ville + 10 à 20 km, en continu, jamais coupée.
- **Formats** : uniquement vertical 9:16 ou 4:5. Vidéos de 20 à 30 secondes avec accroche forte. Lot type : 1 carrousel, 1 image, 2 vidéos.
- **Il faut être vu 5 à 20 fois** avant l'intention d'achat. Une pub par témoignage vidéo de vrai client.
- **Test de conversion sur Meta** : selon lui 50 à 200 €/jour, 5 à 10 €/jour ne suffit plus.
- **Restaurant vide le soir** : événement récurrent, flyer remis aux clients du midi, offre réservée au soir, Too Good To Go avec retrait le soir.
- **Prestataire B2B** : site en landing page avec mots-clés géolocalisés + LinkedIn, pas Google ni Meta.

## 5. Boutique Shopify et conversion

- **Page monoproduit en AIDA** : bénéfices, caractéristiques complètes, avant/après, témoignages, vidéo du produit en situation, FAQ de 8 à 10 questions, réassurance, **puis** le bloc d'achat. Modèles cités : Secretlab, Apple.
- **Panier moyen** : remises par quantité (‑20 % sur le 2e, ‑30 à ‑50 % sur le 3e), upsell et downsell au panier.
- **E-mail dans l'heure après l'achat** avec un code unique limité à 24-48 h vers une collection cachée de produits complémentaires.
- **Abonnement** pour les consommables (café, matcha, croquettes, chaussettes) avec 5 à 10 % de remise.
- **Paiement en plusieurs fois** affiché en top bar pour les produits à 500-1 500 € (Shopify Payments, PayPal, Klarna).
- **Livraison offerte** et intégrée au prix, affichée en haut.
- **FAQ partout** (accueil, fiches, collections, page dédiée), chatbot IA, bouton WhatsApp Business pour les produits chers, quiz « bien choisir mon produit », exit pop-up avec code ‑10 à ‑15 %.
- **Diagnostic si personne ne dépasse l'accueil** : Hotjar + Google Analytics pendant 1 à 2 semaines, puis audit par Claude.
- **Mails post-achat de J à J+365** créés par Claude via Shopify Flow (J+0, 3, 10, 21, 45, 90, 180, 365).
- **Black Friday** : e-mails à J‑30, J‑21, J‑14, J‑7, J‑1 et jour J ; habillage en ligne 2 à 3 jours avant ; durée 1 jour si audience existante, 3 à 5 jours sinon.
- **Ne plus acheter de thème** : partir de Dawn, dupliquer, faire retravailler par l'IA page par page.
- **Niches** : éviter vêtements et chaussures (retours). Valider avec Google Trends + Keyword Planner + IA, pas avec les outils de « produits gagnants ».

Prompt audit d'une boutique qui ne vend pas (V116) :
> Tu es un expert en analyse et en audit de sites e-commerce, notamment avec l'outil Shopify. À l'heure actuelle je ne fais aucune vente ou très peu, je ne sais absolument pas pourquoi. Ta mission est d'auditer de A à Z l'entièreté de ma boutique. Voici les publicités que j'ai mises en place jusqu'à maintenant : […]. Tu dois me fournir un rapport complet, simple à comprendre et détaillé, et me dire exactement ce que je dois modifier. Tu dois être le plus direct et le plus franc possible, ne me mens pas et n'essaie pas d'aller dans mon sens.

Prompt produit monoproduit (V79) :
> Tu es un expert en sourcing de produits pour du dropshipping. Ta mission est de me donner l'ensemble des produits que je peux vendre sur une boutique monoproduit avec la méthodologie AIDA en Google Ads, avec une marge minimale de 100 à 150 € par vente. Je veux que tu me listes les produits les moins dangereux, qui ne sont pas soumis à plein de certifications, du meilleur au moins bon.

## 6. Vendre des sites et des services aux entreprises locales

- **Offres récurrentes** : articles de blog (200 à 500 €/mois), réponse aux avis Google (197 à 297 €/mois), community management (297 à 800 €/mois), maintenance. Il déconseille de vendre des agents IA (risque RGPD).
- **Trouver les clients** :
  - scan Google Maps par l'IA : entreprises sans site, avec un vieux site, ou qui ne répondent pas aux avis ;
  - connecteur Semrush pour repérer les sites mal référencés ;
  - **maquette de page d'accueil envoyée gratuitement avant tout devis** ;
  - courrier papier avec les avis négatifs entourés et une réponse proposée, puis relance téléphonique sous 2 à 7 jours ;
  - séquences lemlist ou La Growth Machine.
- **Conclure** : offrir 1 an d'articles de blog, accepter un geste de 10 % mais jamais diviser le prix, proposer le paiement en 4 fois.
- **Échéancier** : 50 % à la signature par virement (aucun travail avant), 30 % à la validation de la maquette, 20 % à la mise en ligne.
- **Contrat** : ce qui est fait et ce qui n'est pas fait, propriété conservée jusqu'au paiement complet, toute demande après le PV de livraison facturée 100 €/h. Deux PV signés : validation de maquette et livraison sans réserve.
- **Encaissement** : ni espèces ni chèque ; prélèvement SEPA via GoCardless et factures récurrentes via Indy pour le récurrent, virement pour le ponctuel.
- **Communication de l'indépendant** : site optimisé SEO local, un guide de 2 000 à 3 000 mots par semaine, domaine et e-mail pro, avis Google et Trustpilot, jamais de faux avis.

Prompt prospection blog (V159) :
> Je veux, dans le cadre de ma nouvelle activité de rédaction d'articles de blog pour les entreprises, que tu m'aides à trouver grâce à Semrush et à l'analyse des sites internet les meilleurs prospects autour de [zone], à qui je pourrais proposer de la rédaction d'articles de blog, environ 297 € par mois. Je veux que tu me listes les 200 premières entreprises que je dois prospecter, qui ont un site internet mal référencé parce qu'il ne publie pas de contenu textuel, avec une analyse détaillée.

## 7. Méthode de travail avec l'IA

- **Structure de prompt** : « Tu es un expert en… / Ta mission est… / Voici le résultat que j'attends », terminé par « As-tu bien compris la mission ? ».
- **Méta-prompt** : donner tout le contexte, demander « fais-moi le prompt parfait », le coller dans une nouvelle discussion.
- **Apprendre un sujet** : « explique-moi comme à un enfant de 10 ans », conversation épinglée, plan sur 1 à 3 mois, 15 à 20 minutes par jour.
- **Plusieurs connecteurs en même temps** : Shopify + Semrush + Higgsfield se coordonnent.
- **Higgsfield** pour les images produit en situation et les vidéos UGC, à la place d'un créateur payé.
- **Son installation** : Claude Code et Codex en parallèle, abonnements à 100 € chacun ; pas le modèle le plus puissant pour les petites tâches.
- **Prudence** : contrôler ce que fait l'IA, ne jamais donner ses accès privés, pas de compte personnel au travail.

Prompt analyse comptable (V16) :
> Tu es le meilleur expert-comptable, expert des chiffres et de l'analyse des données d'entreprise. Ta mission est de me dire clairement, de la manière la plus simple possible, l'ensemble des points forts et des points faibles de mon entreprise. Je veux que tu me dises les principaux postes de dépenses, les choses à modifier et à revoir afin que mon entreprise soit la plus viable possible.

## 8. Juridique, statut et gestion (France)

- **SIRET obligatoire** dès la première vente ; micro-entreprise au minimum. Adjonction d'activité sur le Guichet unique pour cumuler vente et prestation.
- **Pages légales** : mentions légales, CGV, confidentialité, **médiateur de la consommation** nommé (adhésion en ligne), formulaire de rétractation en lien dans le pied de page.
- **Produits digitaux** : case de renonciation au droit de rétractation au paiement.
- **E-mailing** : lien de désinscription obligatoire, consentement pour les particuliers, pas d'achat de bases B2C.
- **Assurances** : RC Pro + protection juridique au minimum.
- **Avantages du dirigeant de société** (pas en micro) : CESU préfinancés (environ 2 590 €/an) et chèques-vacances.
- **Pas de LLC américaine** pour un débutant qui pilote depuis la France.
- **Nom de domaine** : prendre .fr et .com, vérifier la base marques INPI, 3 syllabes maximum.

## 9. À vérifier avant d'appliquer

- **CESU et chèques-vacances du dirigeant seul** : plafonds annuels et conditions d'éligibilité à valider avec un expert-comptable. Il dit lui-même ne pas l'être.
- **Rétractation « 14 jours + 1 an »** et obligation d'un formulaire en un clic : à vérifier dans les textes.
- **Renonciation à la rétractation sur le digital** : sa formulation est incomplète (accord exprès et confirmation nécessaires).
- **Prospection B2B à froid, scraping Google Maps, envois de masse** : règles CNIL plus strictes que ce qu'il présente.
- **Import d'avis AliExpress** : présenté comme permis avec une mention ; à valider.
- **Paiement en 4 fois PayPal** traité comme crédit à la consommation : il dit lui-même « à vérifier ».
- **« ChatGPT ne peut pas casser le site »** : faux pour les produits, prix et collections, qu'un connecteur modifie en direct.
- **« Pas d'hallucinations en version payante »** : faux.
- **Résultats annoncés** (CTR de 9 %, « 1 client sur 2 achète », 10 clients à 497 € en 30 minutes par mois, site en 30 minutes) : aucune donnée de rentabilité fournie.
- **« Claude s'arrête toujours avant de publier »** : ne pas le tenir pour garanti, surveiller les budgets.

## 10. Ce qu'il vend

Formation « Shopify & IA » finançable CPF et France Travail (organisme Qualiopi), sessions de 15 personnes par quinzaine, présentiel à Agen à 2 190 €, live payant sur la vente de sites vitrines, formations IA en entreprise. Presque chaque vidéo renvoie vers son lien en bio.

## 11. Vidéos à revoir en priorité

| Sujet | Lien |
|---|---|
| Blog SEO automatisé, prompt complet (V2) | https://www.tiktok.com/@meliknakhla/video/7684315532228562209 |
| Méthode Google Search complète (V42) | https://www.tiktok.com/@meliknakhla/video/7689875420061109537 |
| Être cité par ChatGPT + répartition du budget (V71) | https://www.tiktok.com/@meliknakhla/video/7693989539773238561 |
| Campagne créée par Claude, prompt (V80) | https://www.tiktok.com/@meliknakhla/video/7695860971620814112 |
| Retour d'expérience sur cette campagne (V85) | https://www.tiktok.com/@meliknakhla/video/7696586847010524448 |
| Claude + Semrush pour Google Ads (V115) | https://www.tiktok.com/@meliknakhla/video/7702523903389814049 |
| Claude + Shopify + Higgsfield pour Meta (V106) | https://www.tiktok.com/@meliknakhla/video/7701413897877671200 |
| Audit d'une boutique qui ne vend pas (V116) | https://www.tiktok.com/@meliknakhla/video/7702531383448636704 |
| Validation de niche Trends + Keyword Planner (V118) | https://www.tiktok.com/@meliknakhla/video/7702937281509838112 |
| Checklist page monoproduit (V133) | https://www.tiktok.com/@meliknakhla/video/7705146754991246624 |
| Structure et rythme des articles (V146) | https://www.tiktok.com/@meliknakhla/video/7706986684528790817 |
| Services IA et prospection Google Maps (V147) | https://www.tiktok.com/@meliknakhla/video/7706987298562297121 |
| Quatre méthodes pour trouver des clients (V156) | https://www.tiktok.com/@meliknakhla/video/7708858629130145056 |
| Activité blog + prospection Semrush (V159) | https://www.tiktok.com/@meliknakhla/video/7709224848106540321 |
| Contrat, échéancier 50/30/20, PV (V160) | https://www.tiktok.com/@meliknakhla/video/7709571954168057120 |
| Trois techniques pour signer (V176) | https://www.tiktok.com/@meliknakhla/video/7712150302706666791 |
| Mails post-achat J à J+365 par Claude (V174) | https://www.tiktok.com/@meliknakhla/video/7712129478008294689 |
| Prompt d'audit complet de site (V166) | https://www.tiktok.com/@meliknakhla/video/7710689752281795873 |
| CESU du dirigeant (V73, la plus vue) | https://www.tiktok.com/@meliknakhla/video/7694354488559160609 |
| Assurances de l'indépendant (V127) | https://www.tiktok.com/@meliknakhla/video/7704350761055948065 |
| Nom de domaine et INPI (V53) | https://www.tiktok.com/@meliknakhla/video/7691385243302923552 |
| Analyse comptable par IA (V16) | https://www.tiktok.com/@meliknakhla/video/7685853242957335841 |
