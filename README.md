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

À chaque **push sur `main`** touchant `site/`, GitHub Actions synchronise `site/` vers le répertoire
du site sur l'hébergement, par SSH (`rsync`). Rien n'est supprimé sur le serveur : seuls les fichiers
du dépôt sont ajoutés ou remplacés. Le workflow peut aussi être lancé à la main
(onglet **Actions** → *Déploiement Infomaniak* → *Run workflow*).

### Mise en place (une seule fois)

1. **Créer une clé SSH dédiée** (sur ton Mac) :
   ```bash
   ssh-keygen -t ed25519 -C "github-deploy-requiem" -f ~/.ssh/requiem_deploy -N ""
   ```
   → `~/.ssh/requiem_deploy` (privée) et `~/.ssh/requiem_deploy.pub` (publique).

2. **Autoriser la clé publique sur l'hébergement Infomaniak**, pour l'utilisateur SSH
   (`ut6lz_adrien`, SSH activé) : Manager Infomaniak → Hébergement → *FTP / SSH* → menu de
   l'utilisateur → clés SSH, et coller le contenu de `requiem_deploy.pub`.
   À défaut, via la *Console SSH* du Manager :
   ```bash
   mkdir -p ~/.ssh && chmod 700 ~/.ssh
   echo "CONTENU_DE_requiem_deploy.pub" >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys
   ```

3. **Renseigner les secrets GitHub** (dépôt → *Settings* → *Secrets and variables* → *Actions*) :

   | Secret               | Valeur                                                                 |
   |----------------------|------------------------------------------------------------------------|
   | `INFOMANIAK_SSH_KEY` | contenu complet de la clé **privée** `~/.ssh/requiem_deploy`           |
   | `INFOMANIAK_HOST`    | `ut6lz.ftp.infomaniak.com`                                             |
   | `INFOMANIAK_USER`    | `ut6lz_adrien`                                                         |
   | `INFOMANIAK_PATH`    | `/home/clients/76b800d128cf85d6a5688eee5f7ec39f/sites/nicolasduruz.ch/` |

4. Pousser sur `main` (ou lancer le workflow à la main) : le site est en ligne en moins d'une minute.

### Test local de la connexion
```bash
ssh -i ~/.ssh/requiem_deploy ut6lz_adrien@ut6lz.ftp.infomaniak.com "ls /home/clients/76b800d128cf85d6a5688eee5f7ec39f/sites/nicolasduruz.ch/"
```

## Flux de travail au quotidien

**Le dépôt devient la source de vérité.** Toute modification doit passer par lui, sinon elle sera
écrasée au prochain déploiement.

- **Nicolas (mode édition)** : ouvrir le site avec `#edition`, modifier, **Enregistrer** → le
  navigateur produit le `index.html` à jour. Le déposer ensuite dans `site/` sur GitHub
  (*Add file* → *Upload files*, écraser l'ancien, *Commit*) : le déploiement part tout seul.
  Alternative : envoyer le fichier à Adrien, qui commit et pousse.
- **Nouveau dossier de sponsoring** : remplacer `site/dossier/dossier-sponsoring.pdf` (garder ce nom,
  le lien du site pointe dessus).
- **Ne plus modifier `index.html` directement par FTP** : les comptes FTP restent utiles pour
  déposer des fichiers annexes, mais le fichier du site vient du dépôt.

## Notes

- Domaine principal affiché : `requiempourunglacier.ch` (le `.htaccess` y redirige `nicolasduruz.ch`,
  `www.` et `http://`). Le certificat SSL Let's Encrypt couvre les quatre noms.
- La QR-facture (image et PDF) et le logo des partenaires sont embarqués dans `index.html`,
  remplaçables depuis le mode édition (*Réglages* / *Partenaires*).
- Si une page blanche apparaît juste après un déploiement, vider le cache du navigateur : le
  `.htaccess` active la compression, sans mise en cache longue.
