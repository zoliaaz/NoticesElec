# Notices Archives

Archive de notices d'anciens appareils électriques. Le site est public en lecture. Seul le propriétaire du dépôt peut ajouter ou modifier des notices, avec sa clé d'accès GitHub.

## Contenu du dossier

- `index.html` : le site.
- `data/notices.json` : la liste des notices (marque, références, infos, sources…).
- `data/types.json` : la liste des types d'appareil.
- `fichiers/` : les PDF et les schémas, un dossier par notice.
- `n/` : une page par notice, pour Google (créées et mises à jour automatiquement).
- `sitemap.txt` et `robots.txt` : le plan du site pour Google (un fichier texte, une adresse par ligne : c'est le format qui fonctionne avec GitHub Pages) (créés à votre première connexion).

Ne modifiez pas ces fichiers à la main : le site s'en charge.

## Mise en ligne (une seule fois)

1. **Créer le dépôt.** Sur github.com, cliquez sur « + » en haut à droite, puis « New repository ». Donnez-lui un nom, par exemple `notices`, et choisissez **Public**. Cliquez sur « Create repository ».
2. **Déposer les fichiers.** Sur la page du dépôt, cliquez sur « uploading an existing file ». Glissez-y **le contenu** du dossier (`index.html`, `LISEZMOI.md` et les dossiers `data` et `fichiers`), puis cliquez sur « Commit changes ».
3. **Activer le site.** Allez dans « Settings », puis « Pages ». Dans « Branch », choisissez `main` et `/ (root)`, puis cliquez sur « Save ». Au bout d'une ou deux minutes, l'adresse du site s'affiche en haut de cette page, par exemple `https://votre-compte.github.io/notices/`.

## Créer la clé d'accès (pour ajouter et modifier)

1. Sur GitHub, cliquez sur votre photo en haut à droite, puis « Settings ». Tout en bas à gauche, ouvrez « Developer settings », puis « Personal access tokens », puis « Fine-grained tokens ».
2. Cliquez sur « Generate new token ».
   - **Token name** : par exemple `Notices Archives`.
   - **Expiration** : choisissez une durée. À l'expiration, il suffit d'en créer une nouvelle.
   - **Repository access** : « Only select repositories », puis choisissez le dépôt `notices`.
   - **Permissions** : dans « Repository permissions », mettez **Contents** sur **Read and write**. Rien d'autre.
3. Cliquez sur « Generate token » et copiez la clé (elle commence par `github_pat_`). Elle ne s'affiche qu'une fois.
4. Sur le site, cliquez sur « Connexion » en haut à droite. Le compte et le dépôt sont préremplis. Collez la clé, puis cliquez sur « Se connecter ».

À la première connexion, le site crée tout seul le plan du site et met à jour les pages des notices avec la bonne adresse. Un message le confirme.

Faites l'étape 4 une fois sur chaque appareil (ordinateur, téléphone, tablette). La clé reste dans le navigateur de l'appareil.

**Important** : ne mettez jamais la clé dans un fichier du dépôt, et ne la donnez à personne. Avec elle, on peut modifier le dépôt. Si vous pensez qu'elle a fuité, supprimez-la dans GitHub (même menu) et créez-en une autre.

## Utilisation

- **Ajouter une notice** : bouton « + Ajouter une notice ». Une notice peut couvrir plusieurs références : séparez-les par une virgule.
- **Modifier ou supprimer** : bouton « Modifier » sur la notice.
- Les photos de plus de 1,5 Mo sont réduites automatiquement avant l'envoi. Taille maximale d'un fichier : 50 Mo.
- Après un enregistrement, les visiteurs voient la mise à jour au bout d'une à deux minutes, le temps que GitHub republie le site.
- Chaque ajout ou modification est enregistré dans l'historique du dépôt (onglet « Commits »). On peut donc toujours retrouver une version précédente.

## Référencement Google (une seule fois, après la première connexion)

Le site est prêt pour Google : une page par notice, un index de toutes les notices sur l'accueil et un plan du site. Il reste à le signaler à Google :

1. Allez sur **search.google.com/search-console** avec un compte Google, puis cliquez sur « Ajouter une propriété ».
2. Choisissez **« Préfixe de l'URL »** et collez l'adresse du site, par exemple `https://votre-compte.github.io/notices/`.
3. Choisissez la validation par **« Fichier HTML »** : téléchargez le fichier proposé (il commence par `google`) et déposez-le dans le dépôt GitHub, à la racine, avec « Add file », puis « Upload files ». Attendez une ou deux minutes, puis cliquez sur « Valider ».
4. Dans le menu de gauche, ouvrez **« Sitemaps »**, tapez `sitemap.txt` et cliquez sur « Envoyer ».

Comptez ensuite quelques jours à quelques semaines pour que les notices apparaissent dans Google. La Search Console montre les recherches qui amènent des visiteurs.

Pour un bon référencement :
- remplissez bien la **désignation** et **toutes les références** couvertes : c'est ce que Google affiche ;
- ajoutez des **informations complémentaires** quand vous en avez. Le texte aide surtout les notices scannées, dont Google ne peut pas lire le PDF.

L'onglet « Référencement » du site (une fois connecté) a un bouton « Tout régénérer », utile seulement si des fichiers ont été modifiés à la main dans GitHub.
