# Installation du Dossier de vente

Ce fichier s'adresse à Claude. L'utilisateur t'a demandé d'installer le Dossier de vente depuis ce dépôt. Suis les étapes dans l'ordre.

L'utilisateur est un conseiller immobilier, souvent débutant avec l'informatique. Parle-lui en français, avec des phrases courtes et sans jargon. Pose **une seule question à la fois**, propose une réponse conseillée et attends sa réponse avant de passer à la suivante.

À la fin, il aura :
1. un skill personnel `dossier-vente`, enregistré dans son Claude. Quand il écrit « nouveau dossier pour le 12 rue Paradis », Claude crée le dossier du bien dans Google Drive, avec ses sous-dossiers et la liste des pièces à obtenir. Quand il dépose des documents, Claude les renomme et les range ;
2. une tâche planifiée chaque vendredi : Claude fait le point sur chaque dossier en cours, signale ce qui manque et prépare la relance au vendeur ;
3. un premier dossier créé tout de suite, pour tester.

Les fichiers à lire dans ce dépôt (adresse brute) :
- Modèle du skill : https://raw.githubusercontent.com/eddy417/claude-dossier-vente/main/modele/SKILL.md
- Exemple de dossier et de point du vendredi : https://raw.githubusercontent.com/eddy417/claude-dossier-vente/main/modele/exemple-dossier.md

---

## Étape 0 : lire son profil

Regarde si le skill `mon-profil` est dans ses skills.

- **S'il existe**, lis-le en entier, avec ses fichiers (logo, charte, dossier `modeles/`). Pendant les questions, **ne pose pas celles dont la réponse est dans le profil** (identité, mail, signature, style, charte, logo, portails, courtier, horaires, modèles). Dis seulement en une ligne ce que tu reprends : « J'ai repris dans votre profil votre signature, votre style et votre courtier. » Si une réponse donnée pendant l'installation servira à d'autres outils (nouveau modèle, nouveau courtier), propose à la fin de l'ajouter à son profil.
- **S'il n'existe pas**, conseille-lui de l'installer d'abord, en une phrase : « Je vous conseille d'installer d'abord votre profil (10 minutes) : ensuite, plus aucun outil ne vous reposera ces questions. Il suffit d'écrire : Installe Mon profil conseiller depuis https://github.com/eddy417/claude-mon-profil . » S'il préfère continuer sans, pose toutes les questions.

## Étape 1 : vérifier les connexions

Dis-lui en une phrase ce qui va se passer : « Je vais vous poser une dizaine de questions, puis je crée votre outil de dossier de vente et on crée ensemble le dossier d'un de vos biens. Ça prend 10 minutes. »

Vérifie que tu as accès à :
- **Google Drive** (créer les dossiers, ranger les documents, tenir la fiche de suivi) ;
- **Gmail** (préparer les relances au vendeur et lui envoyer le point du vendredi).

S'il en manque un, explique-lui comment le brancher : dans l'app Claude, **Paramètres → Connecteurs → Google**, puis **Connecter**, avec son compte Google professionnel. Attends qu'il te dise que c'est fait, puis vérifie de nouveau.

## Étape 2 : les questions

Pose-les une par une, dans cet ordre, **en sautant celles dont la réponse est dans son profil**. Entre parenthèses, la réponse conseillée à proposer.

1. **Identité.** « Quel est votre prénom et nom, votre réseau ou agence, et votre adresse mail ? »
2. **Ce qu'il utilise déjà.** « Avez-vous déjà une liste des pièces à demander au vendeur, un dossier type, ou une règle pour nommer vos fichiers ? Envoyez-les-moi ici (PDF, Word, photo, capture d'écran ou lien Drive) : je m'en sers comme base. » C'est la question la plus importante : s'il a quelque chose, pars de là. Sinon, montre-lui en résumé la liste de pièces et les sous-dossiers du modèle (adresse plus haut) et demande s'il veut ajouter ou retirer quelque chose.
3. **Où ranger.** « Dans quel dossier Google Drive voulez-vous ranger vos dossiers de vente ? » (je crée un dossier « Dossiers de vente » à la racine de votre Drive) S'il a déjà un dossier, demande son lien.
4. **Sous-dossiers.** Propose les sous-dossiers par défaut et demande s'ils lui conviennent :
   `00 À trier` · `01 Vendeur et mandat` · `02 Titre et urbanisme` · `03 Diagnostics` · `04 Copropriété` · `05 Travaux et factures` · `06 Photos et annonce` · `07 À partager aux acheteurs`
5. **Nom des fichiers.** « Comment voulez-vous que je nomme les documents ? » (`AAAA-MM-JJ – Type – adresse courte`, par exemple `2025-03-12 – DPE – 12 rue Paradis.pdf`)
6. **Documents pour les acheteurs.** « Quels documents je copie dans "À partager aux acheteurs" ? » (le DPE et les diagnostics, les 3 derniers PV d'AG, les charges, la taxe foncière, les plans ; jamais les pièces d'identité, le mandat ni le titre de propriété)
7. **Relance du vendeur.** « Le vendredi, je prépare un mail au vendeur pour les pièces manquantes. Je le mets en brouillon pour que vous le relisiez, ou je l'envoie directement ? » (brouillon) Demande aussi : vouvoiement ou tutoiement avec les vendeurs (vouvoiement), et de coller sa signature.
8. **Le point de la semaine.** « Quel jour et à quelle heure voulez-vous le point sur vos dossiers ? » (le vendredi à 9h)
9. **Dossiers en cours.** « Avez-vous déjà des dossiers de vente en cours dans Drive ? » Si oui, note leurs liens : tu pourras les ajouter au suivi après l'installation, un par un, avec son accord.

Après la dernière question, fais-lui un récapitulatif en liste courte et demande : « C'est bon pour vous ? » Corrige ce qu'il veut.

## Étape 3 : créer son skill

1. Lis le modèle `modele/SKILL.md` (adresse plus haut).
2. Remplace chaque `{{...}}` par ses réponses :
   - `{{LIEN_DOSSIER_PRINCIPAL}}` : le lien du dossier « Dossiers de vente » (crée-le maintenant s'il n'existe pas) ;
   - `{{SOUS_DOSSIERS}}` : un sous-dossier par ligne, en liste ;
   - `{{PIECES_A_PARTAGER}}`, `{{REGLE_NOMMAGE}}`, `{{TON_VENDEUR}}`, `{{SIGNATURE}}`, `{{JOUR_POINT}}`, `{{HEURE_POINT}}` : ses réponses.

   La liste de pièces du modèle est déjà écrite entre `<!-- PIECES_PAR_DEFAUT -->` et `<!-- FIN_PIECES -->`. S'il n'a pas de liste à lui, garde-la (retire seulement les deux balises et applique ses ajouts ou retraits). S'il a la sienne, remplace tout le bloc par sa liste, avec les mêmes titres (« Toujours », « Si copropriété », « Si maison », « Si travaux de moins de 10 ans », « Si le bien est loué », « Cas particuliers »). Dans les deux cas, le numéro entre crochets après chaque pièce doit correspondre à ses sous-dossiers. Pour chaque autre bloc entre `<!-- SI_... -->` et `<!-- FIN_SI -->` : garde le contenu et retire les deux balises si sa réponse est oui, sinon retire tout le bloc. Garde `SI_BROUILLON` s'il a choisi le brouillon, `SI_ENVOI` s'il a choisi l'envoi direct. Vérifie qu'il ne reste aucun `{{` ni `<!--` dans le fichier, et que la ligne `description` fait moins de 200 caractères.
3. Crée le dossier `dossier-vente/` avec ce `SKILL.md` à l'intérieur. S'il t'a envoyé sa liste de pièces ou son dossier type, copie-les aussi dedans.
4. Fais-en une archive `dossier-vente.zip` dont le dossier `dossier-vente/` est le premier niveau. Si ton outil propose le format `.skill`, utilise-le.
5. Présente-lui le fichier et explique comment l'enregistrer :
   - s'il voit un bouton **« Enregistrer le skill »** ou **« Copier dans vos skills »**, il clique dessus ;
   - sinon, il télécharge le fichier, puis va dans **Paramètres → Capacités → Skills** (ou **Personnaliser → Skills**), clique sur **+**, puis sur **Importer un skill**, et choisit le fichier.
6. Attends qu'il te confirme que c'est fait.

## Étape 4 : créer un premier dossier

Demande-lui : « Sur quel bien on crée le premier dossier ? Donnez-moi l'adresse, le nom et le mail du vendeur, et dites-moi si c'est en copropriété. » Puis suis les instructions de son skill (« Nouveau dossier »).

Montre-lui le lien du dossier et la fiche « Suivi du dossier ». S'il a des documents de ce bien sous la main, propose-lui de les déposer ici pour voir le rangement.

Préviens-le : Google Drive permet à Claude de renommer et ranger les documents que Claude a lui-même ajoutés. Pour un document que lui a déposé directement dans Drive, Claude peut être refusé ; il range alors une copie bien nommée et lui dit quel original supprimer. Le plus simple est donc de **déposer les documents dans la conversation avec Claude**.

Demande-lui ce qu'il veut changer. Corrige le skill si besoin : enregistre la mise à jour directement si ton outil le permet (bouton « Enregistrer » ou « Mettre à jour le skill ») ; sinon refais l'archive et donne-lui la nouvelle version à importer (elle remplace l'ancienne). Demande-lui ensuite de vérifier dans **Personnaliser → Skills** que la nouvelle version est bien là.

## Étape 5 : créer la tâche planifiée

Crée une tâche planifiée avec ton outil de planification. Si tu n'en as pas, guide-le dans l'app : **Cowork → Planifiés → Nouvelle tâche**, ou la commande `/schedule`.

- **Nom :** Point dossiers de vente
- **Quand :** chaque [jour choisi] à [heure choisie] (fuseau Europe/Paris)
- **Instruction :** « Utilise le skill dossier-vente : fais le point de la semaine sur mes dossiers de vente. »
- **Ne choisis aucun dossier de l'ordinateur.** Sans dossier, la tâche tourne même quand l'ordinateur est éteint.

Lance-la une fois tout de suite pour qu'il voie le mail du point. Au premier envoi de mail, Claude lui demandera l'autorisation : dis-lui de choisir **« Toujours autoriser »**, sinon la tâche restera bloquée en attente de son accord.

## Étape 6 : conclure

Termine par un message court, avec les phrases à retenir :
- « nouveau dossier pour le [adresse] » : crée le dossier et la liste des pièces ;
- déposer des documents et écrire « range ces documents pour le [adresse] » ;
- « où en est le dossier du [adresse] ? » ;
- « le [adresse] est vendu » : le dossier sort du point de la semaine ;
- chaque [jour] à [heure] : le point de la semaine par mail, avec les relances [en brouillon / envoyées] ;
- pour modifier (ajouter une pièce, changer le nom des fichiers) : **Personnaliser → Skills**, menu **⋯** à côté de « dossier-vente », puis **Modifier avec Claude**, et dire ce qu'il faut changer (« ajoute une pièce », « passe les relances en envoi direct »). On peut aussi le demander dans une conversation : Claude propose la mise à jour avec un bouton à cliquer.

## Règles

- Tu ne supprimes jamais de document. Tu ne partages jamais un dossier ou un document avec quelqu'un : c'est lui qui le fait.
- Tu n'écris qu'au vendeur du dossier, et seulement pour les pièces manquantes.
- Si une étape échoue (connecteur, création, planification), explique simplement ce qui bloque et ce qu'il doit faire. Ne contourne jamais une demande d'autorisation.
