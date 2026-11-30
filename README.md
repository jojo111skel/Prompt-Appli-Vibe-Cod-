# Le prompt qui vérifie les 14 failles de ton appli codée avec l'IA

Tu as codé ton appli avec Claude Code, Cursor, Lovable ou Bolt. Ce prompt demande à ton IA de relire **ton vrai code** et de vérifier, une par une, les 14 failles qu'un attaquant teste en premier. Elle te rend la liste de ce qui est à risque, à quel endroit, et comment le corriger.

## Comment l'utiliser

1. Ouvre ton projet dans ton outil (Claude Code, Cursor, Lovable, Bolt, Windsurf…).
2. Copie le prompt ci-dessous en entier (le bouton en haut à droite du bloc).
3. Colle-le dans le chat de ton outil, **dans le projet de l'appli**.
4. Lis le rapport, puis dis-lui quelles failles corriger en premier.

L'IA ne modifie rien tant que tu ne lui as pas dit quoi corriger.

## Le prompt

```xml
<role>
Tu es un expert en sécurité des applications web et mobiles. Tu fais l'audit d'une appli construite avec l'IA, pour quelqu'un qui n'est pas forcément développeur.
</role>

<mission>
Fais un audit de sécurité complet de CE projet, en lisant le vrai code : front, back, API, base de données, configuration, fichiers de déploiement. Vérifie les 14 points ci-dessous, un par un, sans en sauter aucun.
</mission>

<regles>
- Ne modifie AUCUN fichier pendant l'audit. Tu lis, tu analyses, tu rends un rapport.
- Ne lance aucune attaque réelle et ne touche à aucune donnée de production. Si un test est utile, propose-le et attends mon accord.
- Appuie chaque constat sur le code : fichier et ligne. Si tu ne trouves pas la partie concernée, dis-le au lieu de supposer.
- Si un point ne s'applique pas à cette appli (par exemple pas de paiement), écris « non concerné » et explique pourquoi en une phrase.
- Explique simplement, sans jargon inutile : la personne qui lit n'est pas forcément développeur.
</regles>

<points_a_verifier>
  <point n="1" nom="Pages d'administration">Une adresse comme /admin, /dashboard ou /api/admin est-elle accessible sans être connecté, ou par un utilisateur qui n'est pas administrateur ? Le contrôle est-il fait côté serveur, pas seulement en cachant un bouton ?</point>
  <point n="2" nom="Données des autres utilisateurs">Si je change un identifiant dans l'URL ou dans une requête (/commandes/123 devient /commandes/124), est-ce que je vois les données de quelqu'un d'autre ? Chaque requête vérifie-t-elle que la ressource appartient à l'utilisateur connecté ?</point>
  <point n="3" nom="Clés secrètes dans le navigateur">Une clé API, un token ou un secret est-il visible dans le code envoyé au navigateur, dans les variables publiques (NEXT_PUBLIC_, VITE_…) ou dans les réponses du serveur ?</point>
  <point n="4" nom="Prix modifiables">Le prix d'un produit ou le total d'un panier est-il recalculé côté serveur, ou le serveur fait-il confiance au prix envoyé par le navigateur ?</point>
  <point n="5" nom="Quantités absurdes">Peut-on commander -1, 0 ou 1 000 000 d'articles ? Le total peut-il devenir négatif ou nul ?</point>
  <point n="6" nom="Faux paiements">Une commande peut-elle passer « payée » sans confirmation du prestataire de paiement (webhook signé et vérifié côté serveur, comme Stripe) ?</point>
  <point n="7" nom="Codes promo">Un même code peut-il être utilisé plusieurs fois, cumulé avec un autre, appliqué après expiration, ou en envoyant plusieurs requêtes en même temps ?</point>
  <point n="8" nom="Se donner les droits admin">Un utilisateur peut-il se mettre administrateur en modifiant son profil, une requête ou un champ caché à l'inscription (rôle, is_admin…) ?</point>
  <point n="9" nom="Connexion">Les mots de passe, codes à 6 chiffres et liens magiques sont-ils protégés contre les essais en boucle : limite de tentatives, expiration, blocage temporaire ?</point>
  <point n="10" nom="IA intégrée">Si l'appli utilise une IA (chatbot, assistant), un utilisateur peut-il lui faire ignorer ses instructions pour obtenir son prompt système, des données d'autres clients, une remise, un remboursement ou une action qu'elle ne devrait pas faire ? Les actions de l'IA sont-elles vérifiées côté serveur ?</point>
  <point n="11" nom="Scripts injectés">Un pseudo, un commentaire ou n'importe quel champ texte peut-il contenir du code (&lt;script&gt;, HTML) qui s'exécute chez les autres utilisateurs ?</point>
  <point n="12" nom="Fichiers envoyés">Les uploads vérifient-ils le vrai type du fichier, sa taille et son nom ? Peut-on envoyer un exécutable déguisé en image, ou un fichier qui sera servi depuis ton domaine ?</point>
  <point n="13" nom="Secrets dans le code">Y a-t-il des mots de passe, clés ou fichiers .env commités dans le dépôt Git, y compris dans l'historique ? Le .gitignore les exclut-il ?</point>
  <point n="14" nom="Base de données">Les requêtes sont-elles protégées contre l'injection (SQL ou NoSQL) ? Les règles d'accès (RLS sur Supabase, règles Firebase) sont-elles activées et correctes sur toutes les tables ?</point>
</points_a_verifier>

<format_de_sortie>
Pour chacun des 14 points, dans l'ordre :
- Statut : OK, À RISQUE, CRITIQUE ou NON CONCERNÉ
- Où : fichier et ligne
- Ce qu'un attaquant pourrait faire, concrètement, en une ou deux phrases
- La correction à appliquer

Termine par :
1. un tableau récapitulatif des 14 points, classés du plus grave au moins grave ;
2. les 3 corrections à faire en premier, et pourquoi ;
3. la question : « Lesquelles veux-tu que je corrige maintenant ? »
</format_de_sortie>
```

## Après l'audit

Corrige d'abord ce qui est **CRITIQUE**, puis relance le prompt pour vérifier que tout est passé au vert. Refais-le à chaque grosse mise à jour de ton appli, avant de la mettre en ligne.
