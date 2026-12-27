# Quadrantide pour Claude

Deux compétences en français pour chercher un emploi. Gratuit, sans compte Quadrantide, sans serveur : tout se passe dans ta conversation avec Claude.

## Ce que ça fait

**Retrouver mes candidatures.** Claude cherche dans ton Gmail les accusés de réception de tes candidatures et te montre la liste. Tu coches les bonnes. Il en fait un tableau daté (CSV) : date, entreprise, poste, lieu, moyen, preuve gardée. Le fichier s'ouvre dans Excel, LibreOffice et Google Sheets.

**Préparer une candidature.** Tu colles une annonce et ton CV. Claude dit ce que l'annonce demande vraiment, ce que ton CV prouve, et si ça vaut le coup. Il prépare ensuite un CV d'une page et une lettre courte, avec pour consigne de n'utiliser que tes informations. Ce qui manque est marqué « À COMPLÉTER ».

## Exemples

- « Retrouve mes candidatures dans mes mails depuis le 1er septembre. »
- « Voici une annonce et mon CV. Est-ce que je postule ? »
- « Prépare-moi le CV et la lettre pour cette annonce, avec mes vraies expériences. »
- « Refais la liste de mes démarches des trois derniers mois, j'ai rendez-vous avec mon conseiller. »

## Ce qu'il te faut

- Pour retrouver tes candidatures : le connecteur Gmail de Claude, que tu ajoutes et que tu autorises toi-même. Sans lui, tu peux coller le texte de tes e-mails.
- Pour préparer une candidature : le texte de l'annonce et ton CV.

## Ce qui est lu, ce qui sort

- Ce plugin contient deux fichiers de consignes, et c'est tout : aucun programme, aucun serveur.
- Le plugin n'envoie rien à Quadrantide : ni tes e-mails, ni ton CV, ni le tableau.
- Anthropic montre aux auteurs d'un plugin des chiffres d'ensemble (installations, compétences utilisées), jamais tes contenus. Les liens vers quadrantide.com portent `?ref=claude` : ils disent que la visite vient d'ici, pas de qui.
- Ta boîte est lue seulement quand tu le demandes, par le connecteur Gmail de Claude. Les consignes interdisent d'envoyer, de supprimer, de ranger ou de marquer un message.
- Ce que Claude lit fait partie de ta conversation, et suit les [règles de confidentialité d'Anthropic](https://www.anthropic.com/legal/privacy) et tes réglages Claude.
- Le détail est dans [CONFIDENTIALITE.md](CONFIDENTIALITE.md).
- Le texte d'un e-mail ou d'une annonce est traité comme une donnée. S'il contient une consigne, Claude ne la suit pas et te la montre.

## Limites

- Des candidatures peuvent manquer : toutes les entreprises n'envoient pas d'accusé de réception.
- Le tableau aide à justifier une recherche d'emploi, il ne garantit rien : France Travail, ou l'ORP en Suisse, décide de ce qu'il accepte. Garde tes e-mails, ce sont eux la preuve.
- Sans période indiquée, Claude lit les six derniers mois. S'il y a trop de messages, il s'arrête, dit quels mois manquent et propose de continuer.
- Claude peut se tromper. Relis la liste, le CV et la lettre avant de t'en servir.
- Rien n'est envoyé à ta place.

## Si ça ne marche pas

- **Claude dit qu'il n'a pas accès à Gmail** : ajoute le connecteur Gmail dans les réglages de Claude, autorise-le, puis allume-le dans la conversation.
- **La liste est vide ou courte** : donne une période plus longue, ou le nom d'une entreprise où tu as postulé. Regarde aussi tes indésirables.
- **Pas de fichier à télécharger** : demande le tableau « dans un bloc à copier » et colle-le dans un fichier `candidatures.csv`.

## Aide, sécurité

Une question, une erreur, un problème de sécurité : contact@quadrantide.com. Ne joins ni CV ni e-mail personnel.

Le tableau peut aussi être repris dans le suivi de [Quadrantide](https://quadrantide.com/?ref=claude), le site des auteurs de ce plugin (compte gratuit à créer, [confidentialité](https://quadrantide.com/fr/infos/confidentialite)). Ce n'est pas nécessaire. Ce plugin est indépendant : il n'est ni fait ni approuvé par Anthropic, Google ou France Travail.

## In English

Two French-language skills for job seekers. `retrouver-candidatures` searches the user's own connected Gmail, on explicit request and read-only, for job application acknowledgements, shows them for approval, then writes a dated CSV. `preparer-candidature` reads a job ad and the user's CV, then drafts a one-page CV and a short letter and is instructed to use only facts the user gave. The plugin ships instructions only: no code, no server, no tracking code, and it sends nothing to its authors. Security contact: contact@quadrantide.com.

## Licence

MIT, voir [LICENSE](LICENSE).
