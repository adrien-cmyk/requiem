# Requiem pour un glacier — site web

Site du projet **Requiem pour un glacier** de Nicolas Duruz, en ligne sur
<https://requiempourunglacier.ch> (alias de `nicolasduruz.ch`), hébergé chez Infomaniak.

Le site tient dans **un seul fichier** (`site/index.html`) : HTML, CSS, JavaScript, images et
contenus y sont embarqués. Il intègre son propre **mode édition** (textes, galeries, vidéos,
agenda, presse, partenaires, QR-facture, réglages), accessible sur
`https://requiempourunglacier.ch/#edition` avec le mot de passe convenu.

## Structure du dépôt

```
site/                       ← ce qui est déployé sur le serveur (et rien d'autre)
  index.html                ← le site complet
  .htaccess                 ← compression, protection .git, redirection vers https://requiempourunglacier.ch
  dossier/
    dossier-sponsoring.pdf  ← dossier de sponsoring (lien « Télécharger le dossier » du site)
.github/workflows/deploy.yml ← déploiement automatique vers Infomaniak
```

## Déploiement automatique (GitHub → Infomaniak)

À chaque **push sur `main`** touchant `site/`, GitHub Actions envoie `site/` vers le répertoire du
site sur l'hébergement, en **FTPS** (FTP chiffré) avec un compte FTP dédié. Rien n'est supprimé sur
le serveur : seuls les fichiers du dépôt sont ajoutés ou remplacés. Le workflow peut aussi être lancé
à la main (onglet **Actions** → *Déploiement Infomaniak* → *Run workflow*).

### Mise en place (une seule fois)

1. **Un compte FTP dédié au déploiement**, créé dans le Manager Infomaniak (*Hébergement → FTP / SSH →
   Ajouter un utilisateur*), accès **FTP** uniquement, **répertoire cible `/sites/nicolasduruz.ch`**.
   Ainsi ce compte ne voit que le dossier du site, rien d'autre sur l'hébergement.

2. **Renseigner les secrets GitHub** : dépôt → *Settings* → *Secrets and variables* → *Actions* →
   *New repository secret* (un secret par ligne, nom exact) :

   | Secret                    | Valeur                                                                                   |
   |---------------------------|------------------------------------------------------------------------------------------|
   | `INFOMANIAK_FTP_HOST`     | `ut6lz.ftp.infomaniak.com`                                                               |
   | `INFOMANIAK_FTP_USER`     | l'identifiant du compte FTP (ex. `ut6lz_xxxxx`)                                          |
   | `INFOMANIAK_FTP_PASSWORD` | le mot de passe de ce compte                                                             |
   | `INFOMANIAK_FTP_DIR`      | *facultatif* — laisser **non défini** si le répertoire cible du compte est `/sites/nicolasduruz.ch` ; mettre `sites/nicolasduruz.ch/` si le compte voit toute l'arborescence |

3. Pousser sur `main` (ou lancer le workflow à la main). Le premier déploiement envoie tout
   (≈ 4 Mo), les suivants n'envoient que ce qui a changé. Le résultat est visible dans l'onglet
   **Actions** ; la dernière étape vérifie que `https://requiempourunglacier.ch/` répond.

### Bonnes pratiques
- Ne jamais écrire le mot de passe ailleurs que dans le secret GitHub (ni dans le dépôt, ni dans un
  message). S'il a circulé, le changer dans le Manager puis mettre le secret à jour.
- Le workflow laisse sur le serveur un petit fichier `.ftp-deploy-sync-state.json` (mémoire de ce qui
  a été envoyé) ; le `.htaccess` empêche de le consulter depuis le web.
- Si Infomaniak refusait un jour le FTPS, remplacer `protocol: ftps` par `protocol: ftp` dans
  `.github/workflows/deploy.yml` (moins sûr : à n'utiliser qu'en dépannage).

## Flux de travail au quotidien

**Le dépôt devient la source de vérité.** Toute modification doit passer par lui, sinon elle sera
écrasée au prochain déploiement.

- **Nicolas (mode édition)** : ouvrir le site avec `#edition`, modifier, **Enregistrer** → le
  navigateur produit le `index.html` à jour. Le déposer ensuite dans `site/` sur GitHub
  (*Add file* → *Upload files*, écraser l'ancien, *Commit*) : le déploiement part tout seul.
  Alternative : envoyer le fichier à Adrien, qui commit et pousse.
- **Nouveau dossier de sponsoring** : remplacer `site/dossier/dossier-sponsoring.pdf` (garder ce nom,
  le lien du site pointe dessus).
- **Ne plus modifier `index.html` directement par FTP** : il viendrait d'être écrasé au déploiement
  suivant. Les autres comptes FTP restent utiles pour déposer des fichiers annexes.

## Notes

- Domaine principal affiché : `requiempourunglacier.ch` (le `.htaccess` y redirige `nicolasduruz.ch`,
  `www.` et `http://`). Le certificat SSL Let's Encrypt couvre les quatre noms.
- La QR-facture (image et PDF) et le logo des partenaires sont embarqués dans `index.html`,
  remplaçables depuis le mode édition (*Réglages* / *Partenaires*).
- Si une page blanche apparaît juste après un déploiement, vider le cache du navigateur : le
  `.htaccess` active la compression, sans mise en cache longue.

## Garde-fous du déploiement

- L'Action **vérifie le dossier distant avant tout envoi** : il doit contenir `dossier/` et `index.html` ; s'il contient `sites/` (racine du compte d'hébergement), elle s'arrête en erreur sans rien écrire.
- Le compte FTP utilisé doit avoir pour **répertoire cible `/sites/nicolasduruz.ch`** (Manager Infomaniak → FTP / SSH). C'est lui qui cantonne réellement le déploiement à ce seul site.
- Le `.htaccess` du site ne réagit qu'aux domaines `nicolasduruz.ch` / `requiempourunglacier.ch`.
- Après envoi, la taille de la page servie sur `https://requiempourunglacier.ch/` est comparée à celle du dépôt.
