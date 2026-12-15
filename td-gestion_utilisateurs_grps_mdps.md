# Compte rendu TD : gestion des utilisateurs, des groupes et des mots de passe

**Environnement :** Red Hat Enterprise Linux 10.1
---

## Exercice 1 — Lire les fichiers de comptes

### Question 1

> **Nommez les 7 champs de la ligne de amira dans /etc/passwd. Que signifie le x du deuxième champ ?**

**Réponse :** les 7 champs sont : le nom de l'utilisateur (amira), le mot de passe, l'UID, le GID du groupe, la description, le répertoire personnel et le shell correspondant (bash). Le `x` signifie que le mot de passe chiffré (haché) n'est pas stocké dans `/etc/passwd` mais dans `/etc/shadow`.

---

### Question 2

> **Quel est le groupe principal de amira ? Pourquoi amira n'apparaît-elle pas dans la ligne dev de /etc/group ?**

**Réponse :** le groupe principal de amira est dev (2001). La ligne dev de `/etc/group` affiche les membres du groupe dev comme groupe secondaire, par contre amira est membre du groupe dev comme groupe principal. Stagiaire et karim sont membres de dev comme groupe secondaire.

---

### Question 3

> **Quels comptes sont des comptes système, et lesquels sont des utilisateurs ordinaires ? Justifiez avec l'UID.**

**Réponse :** sur Red Hat, les UID de 1 à 999 sont réservés aux comptes système et les utilisateurs ordinaires ont un UID à partir de 1000.
- root (UID 0) est le superutilisateur.
- daemon (UID 2) est un compte système.
- amira (UID 3001) et stagiaire (UID 3004) sont des utilisateurs ordinaires. Le shell nologin de stagiaire l'empêche de se connecter mais ne change pas son type de compte.

---

### Question 4

> **Le compte stagiaire peut-il ouvrir une session interactive ? Pourquoi ?**

**Réponse :** le compte stagiaire ne peut pas ouvrir une session interactive, il a nologin comme shell au lieu de bash.

---

### Question 5

> **Le groupe reseau a-t-il des membres secondaires ?**

**Réponse :** non, le groupe reseau n'a pas de membres secondaires.

---

### Question 6

> **Dans /etc/shadow, 20759 correspond au 2 novembre 2026. Expliquez chacun des champs 3 à 8 de la ligne de amira.**

**Réponse :** les dates sont comptées en jours depuis le 1er janvier 1970.
- Champ 3 (20759) : date du dernier changement du mot de passe, le 2 novembre 2026.
- Champ 4 (2) : amira doit attendre 2 jours avant de pouvoir changer son mot de passe.
- Champ 5 (45) : le mot de passe expire 45 jours après le dernier changement.
- Champ 6 (7) : amira est avertie 7 jours avant l'expiration du mot de passe.
- Champ 7 (5) : après l'expiration, elle a encore 5 jours pour se connecter et changer son mot de passe, sinon le compte est désactivé.
- Champ 8 (20999) : date d'expiration du compte (et non du mot de passe), le 30 juin 2027.

---

### Question 7

> **Pourquoi /etc/passwd est-il lisible par tous alors que /etc/shadow ne l'est que par root ?**

**Réponse :** `/etc/passwd` contient des informations sur l'utilisateur, son groupe et si un mot de passe est ajouté, alors que `/etc/shadow` contient des données confidentielles comme le mot de passe.

---

## Exercice 2 — Créer les groupes et les comptes

### Question 1

> **Affichez les valeurs par défaut de useradd. Quel shell et quel répertoire de base un nouveau compte recevra-t-il ?**

**Commande :**

```bash
useradd -D
```

**Résultat :**

```text
GROUP=100
GROUPS=
HOME=/home
INACTIVE=-1
EXPIRE=
SHELL=/bin/bash
SKEL=/etc/skel
USRSKEL=/usr/etc/skel
CREATE_MAIL_SPOOL=yes
LOG_INIT=yes
```

**Réponse :** shell `/bin/bash` par défaut et répertoire `/home`.

---

### Question 2

> **Créez les groupes dev (GID 2001) et reseau (GID 2002), puis le groupe compta sans fixer son GID. Vérifiez les trois lignes dans /etc/group.**

**Commandes :**

```bash
groupadd -g 2001 dev
groupadd -g 2002 reseau
groupadd compta
cat /etc/group
```

**Résultat :**

```text
[…]
dev:x:2001:
reseau:x:2002:
compta:x:3101:
```

**Réponse :** `groupadd` crée un groupe et `-g` fixe son GID. Les groupes dev (2001), reseau (2002) et compta sont créés. Sans `-g`, compta a reçu automatiquement le GID 3101, le premier GID libre après le plus grand GID déjà utilisé. Le 4e champ est vide : les groupes n'ont pas encore de membres secondaires.

---

### Question 3

> **Créez amira avec l'UID 3001, le commentaire « Amira Ben Salah, developpeuse », le groupe principal dev et le shell /bin/bash.**

**Commandes :**

```bash
useradd -u 3001 -c 'Amira Ben Salah, developpeuse' -g dev -s /bin/bash amira
```

**Résultat :**

```text
amira:x:3001:2001:Amira Ben Salah, developpeuse:/home/amira:/bin/bash
```

**Réponse :** amira est créée avec l'UID 3001 (`-u`), le commentaire demandé (`-c`, entre guillemets à cause des espaces), le groupe principal dev (`-g`, GID 2001) et le shell `/bin/bash` (`-s`). Le nom du compte se place à la fin de la commande.

---

### Question 4

> **Créez karim (UID 3002, commentaire « Karim Trabelsi, admin reseau ») avec reseau comme groupe principal et dev comme groupe secondaire. Son répertoire personnel doit se trouver sous /srv/equipes.**

**Commandes :**

```bash
mkdir -p /srv/equipes
useradd -u 3002 -c 'Karim Trabelsi, admin reseau' -g reseau -G dev -b /srv/equipes karim
```

**Résultat :**

```text
karim:x:3002:2002:Karim Trabelsi, admin reseau:/srv/equipes/karim:/bin/bash
```

**Réponse :** karim est créé avec l'UID 3002, le groupe principal reseau (`-g`), le groupe secondaire dev (`-G`) et son répertoire personnel `/srv/equipes/karim`. L'option `-b` donne le répertoire de base, auquel `useradd` ajoute le nom du compte ; le répertoire `/srv/equipes` doit exister avant, d'où le `mkdir -p`.

---

### Question 5

> **Créez sami avec le groupe principal compta.**

**Commande :**

```bash
useradd -g compta sami
```

**Résultat :**

```text
sami:x:3005:3101::/home/sami:/bin/bash
```

**Réponse :** sami est créé avec le groupe principal compta (GID 3101). Sans `-u`, il reçoit automatiquement l'UID 3005, le plus grand UID déjà utilisé + 1.

---

### Question 6

> **Créez stagiaire avec un groupe privé (comportement par défaut) et le groupe secondaire dev.**

**Commande :**

```bash
useradd -G dev stagiaire
```

**Résultat :**

```text
stagiaire:x:3006:3006::/home/stagiaire:/bin/bash
```

**Réponse :** sans `-g`, `useradd` crée automatiquement un groupe privé du même nom que le compte (stagiaire, GID 3006), qui devient son groupe principal. `-G dev` ajoute dev comme groupe secondaire.

**Vérification des questions 3 à 6 :**

```bash
grep -E '^(amira|karim|sami|stagiaire):' /etc/passwd
```

```text
amira:x:3001:2001:Amira Ben Salah, developpeuse:/home/amira:/bin/bash
sami:x:3005:3101::/home/sami:/bin/bash
stagiaire:x:3006:3006::/home/stagiaire:/bin/bash
karim:x:3002:2002:Karim Trabelsi, admin reseau:/srv/equipes/karim:/bin/bash
```

---

### Question 7

> **Donnez le mot de passe Tekup2026! à chacun des quatre comptes.**

**Commandes :**

```bash
for u in amira karim sami stagiaire; do echo "$u:Tekup2026!" | chpasswd; done
for u in amira karim sami stagiaire; do passwd -S $u; done
```

**Résultat :**

```text
amira P 2026-12-14 0 99999 7 -1
karim P 2026-12-14 0 99999 7 -1
sami P 2026-12-14 0 99999 7 -1
stagiaire P 2026-12-14 0 99999 7 -1
```

**Réponse :** la boucle `for` donne le mot de passe à chaque compte : `echo` produit une ligne `login:motdepasse` envoyée à `chpasswd`, qui hache le mot de passe et l'enregistre dans `/etc/shadow`. `passwd -S` affiche l'état P (mot de passe défini) pour les quatre comptes.

---

### Question 8

> **Vérifiez avec id l'UID, le GID et les groupes de chaque compte. Que contient le répertoire personnel de amira juste après sa création, et d'où viennent ces fichiers ?**

**Commande :**

```bash
for u in amira karim sami stagiaire; do id $u; done
```

**Résultat :**

```text
uid=3001(amira) gid=2001(dev) groups=2001(dev)
uid=3002(karim) gid=2002(reseau) groups=2002(reseau),2001(dev)
uid=3005(sami) gid=3101(compta) groups=3101(compta)
uid=3006(stagiaire) gid=3006(stagiaire) groups=3006(stagiaire),2001(dev)
```

**Commandes :**

```bash
ls /home/amira
ls -la /home/amira
```

**Résultat :**

```text
NEWS
```

```text
drwx------.  3 amira dev   135 Dec 13 19:04 .
drwxr-xr-x. 19 root  root 4096 Dec 13 19:10 ..
-rw-r--r--.  1 amira dev    18 Oct 28  2024 .bash_logout
-rw-r--r--.  1 amira dev   144 Oct 28  2024 .bash_profile
-rw-r--r--.  1 amira dev   522 Oct 28  2024 .bashrc
-rw-r--r--.  1 amira dev   172 Aug  5  2025 .kshrc
drwxr-xr-x.  4 amira dev    39 Oct  8 06:49 .mozilla
-rw-r--r--.  1 amira dev     0 Nov  5 06:03 NEWS
-rw-r--r--.  1 amira dev   299 Oct 28  2024 .zprofile
-rw-r--r--.  1 amira dev   658 Oct 28  2024 .zshrc
```

**Réponse :** avec `ls`, j'ai trouvé que NEWS ; avec `ls -la`, j'ai trouvé les fichiers cachés. Ces fichiers (fichiers de configuration du shell comme `.bashrc` et `.bash_profile`) viennent de `/etc/skel` : `useradd` copie ce répertoire modèle dans chaque nouveau répertoire personnel (`SKEL=/etc/skel` dans `useradd -D`).

---

## Exercice 3 — Modifier les comptes

### Question 1

> **Karim doit aussi accéder aux fichiers de la comptabilité. Un collègue tape usermod -G compta karim. Lancez cette commande, puis affichez id karim. Quel problème constatez-vous ?**

**Commandes :**

```bash
usermod -G compta karim
id karim
```

**Réponse :** `id karim` montre que karim est bien membre de compta mais qu'il n'est plus membre de dev. L'option `-G` seule remplace toute la liste des groupes secondaires au lieu d'ajouter le nouveau groupe.

---

### Question 2

> **Corrigez la situation : karim doit être membre de dev et de compta. Quelle option aurait évité le problème ?**

**Commandes :**

```bash
usermod -aG dev karim
id karim
```

**Résultat :**

```text
uid=3002(karim) gid=2002(reseau) groups=2002(reseau),2001(dev),3101(compta)
```

**Réponse :** karim est de nouveau membre de dev et reste membre de compta. L'option `-a` (append), utilisée avec `-G`, aurait évité le problème : elle ajoute le groupe sans retirer les autres (`usermod -aG compta karim`).

---

### Question 3

> **Le stagiaire ne doit plus ouvrir de session interactive : changez son shell en /sbin/nologin.**

**Commande :**

```bash
usermod -s /sbin/nologin stagiaire
grep '^stagiaire:' /etc/passwd
```

**Résultat :**

```text
stagiaire:x:3006:3006::/home/stagiaire:/sbin/nologin
```

**Réponse :** `usermod -s` change le shell de connexion (7e champ de `/etc/passwd`). Avec `/sbin/nologin`, stagiaire ne peut plus ouvrir de session : à la connexion, le message `This account is currently not available.` s'affiche et la session se ferme.

---

### Question 4

> **Bloquez le compte stagiaire pendant son absence. Quel caractère apparaît alors au début du deuxième champ de sa ligne dans /etc/shadow ? Débloquez-le ensuite.**

**Commandes :**

```bash
usermod -L stagiaire
grep -E 'stagiaire' /etc/shadow
```

**Résultat :**

```text
stagiaire:!$y$j9T$eqxcwhphbT4I5RKppuPWh.$ze7BQxI2PxQBtjzVK8dEAtDf5PGZd8FFfsIaRO5xw1B:20801:0:99999:7:::
```

**Commandes :**

```bash
usermod -U stagiaire
grep '^stagiaire:' /etc/shadow
```

**Résultat :**

```text
stagiaire:$y$j9T$eqxcwhphbT4I5RKppuPWh.$ze7BQxI2PxQBtjzVK8dEAtDf5PGZd8FFfsIaRO5xw1B:20801:0:99999:7:::
```

**Réponse :** quand le compte est bloqué, un `!` apparaît au début du deuxième champ, devant le mot de passe haché : aucun mot de passe ne peut alors être accepté. Après `usermod -U`, le `!` disparaît et le compte fonctionne de nouveau avec le même mot de passe.

---

### Question 5

> **Changez le commentaire de sami en « Sami Gharbi, comptable ».**

**Commandes :**

```bash
usermod -c 'Sami Gharbi, comptable' sami
grep 'sami' /etc/passwd
```

**Résultat :**

```text
sami:x:3005:3101:Sami Gharbi, comptable:/home/sami:/bin/bash
```

**Réponse :** `usermod -c` modifie le commentaire (5e champ de `/etc/passwd`), qui contient maintenant `Sami Gharbi, comptable`.

---

### Question 6

> **Le GID de compta doit devenir 2100. Faites la modification, puis vérifiez que sami a toujours compta comme groupe principal.**

**Commandes :**

```bash
groupmod -g 2100 compta
id sami
```

**Résultat :**

```text
uid=3005(sami) gid=2100(compta) groups=2100(compta)
```

**Réponse :** `groupmod -g` change le GID du groupe compta en 2100. sami a toujours compta comme groupe principal (`gid=2100(compta)`), car `groupmod` met aussi à jour le GID dans `/etc/passwd`. Les fichiers déjà créés gardent par contre l'ancien GID 3101.

---

### Question 7

> **Déplacez le répertoire personnel de sami vers /srv/equipes/sami, avec son contenu. Pourquoi -d seul ne suffit-il pas ?**

**Commande :**

```bash
usermod -m -d /srv/equipes/sami sami
```

**Réponse :** `-d` seul change seulement le chemin du répertoire personnel dans `/etc/passwd`, mais les fichiers restent dans l'ancien répertoire `/home/sami` et le nouveau n'est pas créé. Il faut ajouter `-m` (move) pour déplacer aussi le contenu.

---

### Question 8

> **Affichez les groupes de karim, puis la liste des membres du groupe dev. Quelles deux commandes utilisez-vous ?**

**Commandes :**

```bash
groups karim
getent group dev
```

**Résultat :**

```text
karim : reseau dev compta
```

```text
dev:x:2001:stagiaire,karim
```

**Réponse :** j'utilise `groups karim` pour afficher les groupes de karim (reseau, dev et compta) et `getent group dev` pour afficher les membres de dev. amira n'apparaît pas dans cette liste parce que dev est son groupe principal : la ligne de `/etc/group` n'affiche que les membres secondaires.

---

## Exercice 4 — su et sudo

### Question 1

> **Depuis votre compte, ouvrez un shell en tant que amira avec su amira, puis avec su - amira. Comparez le résultat de pwd dans les deux cas et expliquez la différence.**

**Commandes :**

```bash
su amira
pwd
```

**Résultat :**

```text
/
```

**Commandes :**

```bash
su - amira
pwd
```

**Résultat :**

```text
Password:
Last login: Mon Dec 14 09:40:34 EST 2026 on pts/1
/home/amira
```

**Réponse :** avec `su amira`, on change d'identité de root vers amira, mais on reste dans le répertoire et l'environnement de root : `pwd` affiche `/`, le répertoire où était root. Avec `su - amira`, c'est comme si on se connectait en tant que amira : on arrive dans son répertoire personnel (`/home/amira`) avec son environnement.

---

### Question 2

> **En tant que amira, lancez sudo whoami. Quel message obtenez-vous ?**

**Commandes :**

```bash
su - amira
sudo whoami
```

**Réponse :** après le mot de passe de amira, sudo refuse avec le message `amira is not in the sudoers file`. amira n'a pas le droit d'utiliser sudo : elle n'est pas dans le groupe wheel et aucune règle de `/etc/sudoers` ne la concerne.

---

### Question 3

> **Karim est administrateur réseau : il doit pouvoir utiliser toutes les commandes avec sudo. Donnez-lui ce droit sans modifier /etc/sudoers. Quelle ligne déjà présente dans /etc/sudoers rend cela possible ?**

**Commande :**

```bash
usermod -aG wheel karim
```

**Réponse :** j'ajoute karim au groupe `wheel` avec `-aG` pour qu'il garde ses autres groupes. C'est possible grâce à la ligne `%wheel  ALL=(ALL)  ALL` déjà présente dans `/etc/sudoers` : tous les membres du groupe wheel (le `%` indique un groupe) peuvent lancer toutes les commandes avec sudo.

---

### Question 4

> **Les développeurs amira et karim doivent seulement pouvoir installer des paquets. Avec visudo, créez l'alias d'utilisateurs DEV_GRP et l'alias de commandes PKG_CMD (/usr/bin/dnf, /usr/bin/rpm), puis associez-les.**

**Commande :**

```bash
visudo
```

**Lignes ajoutées à la fin de `/etc/sudoers` :**

```text
User_Alias DEV_GRP = amira, karim
Cmnd_Alias PKG_CMD = /usr/bin/dnf, /usr/bin/rpm
DEV_GRP ALL=(ALL) PKG_CMD
```

**Réponse :** `User_Alias` crée l'alias d'utilisateurs DEV_GRP (amira et karim), `Cmnd_Alias` crée l'alias de commandes PKG_CMD (dnf et rpm, avec leur chemin complet), et la dernière ligne les associe : les membres de DEV_GRP peuvent lancer les commandes de PKG_CMD avec sudo. DEV_GRP s'écrit sans `%` car ce n'est pas un groupe Linux mais un alias défini dans sudoers. On passe par `visudo` car il vérifie la syntaxe avant d'enregistrer.

---

### Question 5

> **Un collègue propose User_Alias DEV-GRP = amira, karim. Que répond visudo ? Pourquoi ?**

**Réponse :** visudo refuse d'enregistrer et signale une **erreur de syntaxe** (`syntax error`) sur cette ligne, puis demande `What now?`. Le nom d'un alias doit commencer par une majuscule et ne contenir que des **majuscules, des chiffres et le caractère `_`** : le tiret `-` est interdit. Il faut écrire `DEV_GRP`.

---

### Question 6

> **En tant que amira, affichez les commandes qu'elle a le droit de lancer avec sudo.**

**Commandes :**

```bash
su - amira
sudo -l
```

**Réponse :** `sudo -l` (list) affiche les droits sudo de l'utilisateur qui la lance. amira n'a le droit de lancer que `/usr/bin/dnf` et `/usr/bin/rpm`, grâce à la règle de la question 4. On ne peut pas utiliser `grep` sur `/etc/sudoers`, car amira n'a pas le droit de lire ce fichier.

---

## Exercice 5 — Politique de mot de passe avec chage

### Partie A — Appliquer

> **1. Le mot de passe ne peut pas être changé avant 2 jours.**

**Commande :**

```bash
chage -m 2 amira
```

---

> **2. Il expire 45 jours après le dernier changement.**
> **3. L'utilisatrice est prévenue 7 jours avant l'expiration.**
> **4. Après l'expiration, elle a encore 5 jours pour se connecter et le changer ; ensuite le compte est désactivé.**
> **5. Son compte expire le 30 juin 2027 (fin de contrat).**
> **6. Affichez le résultat avec chage -l amira.**

**Commandes :**

```bash
chage -M 45 amira
chage -W 7 amira
chage -I 5 amira
chage -E 2027-06-30 amira
chage -l amira
```

**Résultat :**

```text
Last password change					: Dec 14, 2026
Password expires					: Jan 28, 2027
Password inactive					: Feb 02, 2027
Account expires						: Jun 30, 2027
Minimum number of days between password change		: 2
Maximum number of days between password change		: 45
Number of days of warning before password expires	: 7
```

**Réponse :**
- `-m 2` : minimum de 2 jours avant de pouvoir changer le mot de passe.
- `-M 45` : le mot de passe expire 45 jours après le dernier changement (14 déc. 2026 + 45 jours = 28 janv. 2027).
- `-W 7` : avertissement 7 jours avant l'expiration.
- `-I 5` : après l'expiration, 5 jours pour se connecter et changer le mot de passe, sinon le compte est désactivé (28 janv. + 5 jours = 2 févr. 2027).
- `-E 2027-06-30` : date d'expiration du compte, au format année-mois-jour.

On aurait pu tout faire en une seule commande : `chage -m 2 -M 45 -W 7 -I 5 -E 2027-06-30 amira`.

---

### Partie B — Lire

> **Le dernier changement du mot de passe de amira date du 2 novembre 2026. Sans lancer de commande, calculez : 1. le premier jour où elle peut changer son mot de passe ; 2. la date d'expiration du mot de passe ; 3. le premier jour où elle reçoit un avertissement ; 4. la date à laquelle le compte est désactivé si elle ne change pas son mot de passe.**

**Réponse :**

| | Calcul | Date |
| --- | --- | --- |
| 1. Changement possible | 2 nov. + 2 jours | 4 novembre 2026 |
| 2. Expiration du mot de passe | 2 nov. + 45 jours (28 jours en novembre + 17 en décembre) | 17 décembre 2026 |
| 3. Premier avertissement | 17 déc. − 7 jours | 10 décembre 2026 |
| 4. Désactivation du compte | 17 déc. + 5 jours d'inactivité | 22 décembre 2026 |

L'avertissement arrive avant l'expiration (on retire 7 jours), l'inactivité vient après (on ajoute 5 jours). La désactivation est différente de l'expiration du compte (`-E`, 30 juin 2027), qui est une date fixe.

**Vérification :**

```bash
chage -d 2026-11-02 amira
chage -l amira
```

`chage -d` modifie la date du dernier changement du mot de passe (champ 3 de `/etc/shadow`) ; les autres dates sont recalculées à partir d'elle.

---

### Partie C — Premier jour

> **Le compte sami vient d'être créé. Forcez Sami à changer son mot de passe lors de sa première connexion. Pourquoi faut-il lancer cette commande après passwd sami ?**

**Commandes :**

```bash
passwd sami
chage -d 0 sami
```

**Réponse :** `chage -d 0` met la date du dernier changement à 0 : le mot de passe est considéré comme jamais changé, donc sami doit en choisir un nouveau à sa première connexion. Il faut lancer cette commande après `passwd sami`, car `passwd` remet la date du dernier changement au jour même et effacerait le 0. De plus, sans mot de passe, sami ne pourrait pas se connecter du tout pour le changer.

---

### Partie D — passwd

> **Verrouillez le mot de passe de stagiaire avec passwd, affichez son état, puis déverrouillez-le.**

**Commandes :**

```bash
passwd -l stagiaire
passwd -S stagiaire
```

**Résultat :**

```text
stagiaire L 2026-12-14 0 99999 7 -1
```

**Commandes :**

```bash
passwd -u stagiaire
passwd -S stagiaire
```

**Résultat :**

```text
passwd: password changed.
stagiaire P 2026-12-14 0 99999 7 -1
```

**Réponse :** `passwd -l` (lock) verrouille le mot de passe : `passwd -S` affiche l'état **L** (locked). `passwd -u` (unlock) le déverrouille : l'état redevient **P** (mot de passe utilisable). Comme `usermod -L`, `passwd -l` ajoute un `!` devant le mot de passe haché dans `/etc/shadow`. La date du dernier changement (2026-12-14) ne change pas : le mot de passe reste le même.

---

## Exercice 6 — Robustesse des mots de passe

### Question 1

> **Modifiez /etc/security/pwquality.conf pour appliquer ces règles. Donnez les lignes ajoutées ou décommentées.**

**Commande :**

```bash
nano /etc/security/pwquality.conf
```

**Lignes ajoutées :**

```text
minlen = 10
ucredit = -1
lcredit = -1
dcredit = -1
difok = 4
maxrepeat = 3
```

**Réponse :**
- `minlen = 10` : au moins 10 caractères.
- `ucredit = -1`, `lcredit = -1`, `dcredit = -1` : au moins une majuscule, une minuscule et un chiffre.
- `difok = 4` : au moins 4 caractères différents de l'ancien mot de passe.
- `maxrepeat = 3` : pas plus de 3 caractères identiques consécutifs.

---

### Question 2

> **Connecté en tant que amira, essayez de choisir successivement netsoft, Netsoft2026 et Netsoft20266667. Lesquels sont refusés, et pour quelle règle ?**

**Commandes :**

```bash
su - amira
passwd
```

**Réponse :**
- `netsoft` est **refusé** : il n'a que 7 caractères (`minlen = 10`), et il n'a ni majuscule ni chiffre (`ucredit`, `dcredit`).
- `Netsoft2026` est **accepté** : 11 caractères, une majuscule, des minuscules, des chiffres, assez différent de l'ancien mot de passe et pas de répétition.
- `Netsoft20266667` est **refusé** : il contient quatre `6` consécutifs (`maxrepeat = 3`). De plus, par rapport à l'ancien mot de passe `Netsoft2026`, seul le `7` est nouveau : il a moins de 4 caractères différents (`difok = 4`).

---

### Question 3

> **Root peut-il quand même donner à amira le mot de passe abc avec passwd amira ? Que conclure sur la portée de ces règles ?**

**Commande :**

```bash
passwd amira
```

**Réponse :** oui, root peut donner le mot de passe `abc` à amira. `passwd` affiche un avertissement (`BAD PASSWORD`) mais accepte quand même. Ces règles ne s'appliquent qu'aux utilisateurs qui changent leur propre mot de passe ; root n'est pas bloqué (sauf si on ajoute l'option `enforce_for_root`).

---

### Question 4

> **Que signifie une valeur négative comme dcredit = -1 ?**

**Réponse :** une valeur négative signifie « au moins » : `dcredit = -1` oblige à mettre au moins 1 chiffre (et `-2` au moins 2). Une valeur positive ne rend pas le type obligatoire : chaque caractère de ce type donne seulement un bonus sur la longueur minimale.

---

## Exercice 7 — Départ d'un employé et synthèse

### Partie A — Suppression

> **1. En tant que amira, créez le fichier /tmp/rapport_amira.txt.**
> **2. Amira quitte NetSoft. Supprimez son compte sans l'option -r. Que deviennent son répertoire personnel et /tmp/rapport_amira.txt ? Que montre ls -l /tmp/rapport_amira.txt dans les colonnes propriétaire et groupe ?**

Le compte amira ayant déjà été supprimé, les questions 1 et 2 ont été réalisées avec le compte **stagiaire** (UID 3006). Comme son shell est `/sbin/nologin`, on force bash avec `-s /bin/bash`.

**Commandes :**

```bash
su - stagiaire -s /bin/bash -c 'touch /tmp/rapport_stagiaire.txt'
ls -l /tmp/rapport_stagiaire.txt
```

**Résultat :**

```text
-rw-r--r--. 1 stagiaire stagiaire 0 Dec 15 17:53 /tmp/rapport_stagiaire.txt
```

**Commandes :**

```bash
userdel stagiaire
ls -l /tmp/rapport_stagiaire.txt
ls -ld /home/stagiaire
```

**Réponse :** sans `-r`, `userdel` supprime seulement le compte (ses lignes dans `/etc/passwd`, `/etc/shadow` et `/etc/group`). Le répertoire personnel `/home/stagiaire` et le fichier `/tmp/rapport_stagiaire.txt` restent sur le disque. Dans les colonnes propriétaire et groupe, `ls -l` n'affiche plus de nom mais les numéros **3006 3006** : le système enregistre l'UID et le GID sur chaque fichier, et ces numéros ne correspondent plus à aucun compte dans `/etc/passwd` ni à aucun groupe dans `/etc/group`. Ce sont des fichiers **orphelins**.

---

> **3. Retrouvez tous les fichiers qui appartenaient à l'UID 3001 sur le système, sans afficher les erreurs.**

**Commandes :**

```bash
find / -uid 3001 2>/dev/null
find / -uid 3006 2>/dev/null
```

**Réponse :** `find /` cherche dans tout le système, `-uid` sélectionne les fichiers par numéro de propriétaire (le nom n'existe plus, donc `-user` ne fonctionne pas) et `2>/dev/null` envoie les erreurs (`Permission denied`) vers `/dev/null`. La commande `find / -nouser 2>/dev/null` retrouve aussi tous les fichiers orphelins, quel que soit leur UID.

---

> **4. Pourquoi ces fichiers orphelins posent-ils un problème de sécurité si un nouvel utilisateur reçoit plus tard l'UID 3001 ?**

**Réponse :** le système enregistre l'UID du propriétaire sur chaque fichier, pas son nom. Si un nouvel utilisateur reçoit plus tard l'UID 3001, il devient automatiquement propriétaire de tous les fichiers orphelins de amira : il peut lire, modifier ou supprimer ses données sans y avoir été autorisé. Il faut donc supprimer ces fichiers (`userdel -r`) ou les attribuer à un autre utilisateur (`chown`) quand un compte est supprimé.

---

> **5. Supprimez le groupe reseau. Que répond groupdel tant que karim existe ? Pourquoi ?**

**Commande :**

```bash
groupdel reseau
```

**Réponse :** `groupdel` refuse (`cannot remove the primary group of user 'karim'`) : on ne peut pas supprimer un groupe tant qu'il est le groupe principal d'un utilisateur. karim aurait sinon un groupe principal qui n'existe plus. Pour le supprimer, il faudrait d'abord changer le groupe principal de karim (`usermod -g`) ou supprimer karim.

---

### Partie B — Synthèse (type RHCSA)

> **1. Créez le groupe audit avec le GID 4000.**
> **2. Créez l'utilisateur auditeur (UID 4001), avec audit comme groupe secondaire et le mot de passe Tekup2026!.**
> **3. auditeur doit pouvoir utiliser sudo.**
> **4. Son mot de passe expire tous les 30 jours et ne peut pas être changé avant 3 jours.**
> **5. Son compte expire le 31 décembre 2026.**
> **6. Il doit changer son mot de passe à la première connexion.**
> **7. Copiez dans /root/audit/ tous les fichiers ordinaires appartenant à karim.**

**Commandes :**

```bash
groupadd -g 4000 audit
useradd -u 4001 -G audit auditeur
echo 'auditeur:Tekup2026!' | chpasswd
usermod -aG wheel auditeur
chage -M 30 -m 3 auditeur
chage -E 2026-12-31 auditeur
chage -d 0 auditeur
mkdir -p /root/audit
find / -type f -user karim -exec cp {} /root/audit/ \; 2>/dev/null
```

**Vérification :**

```bash
id auditeur
chage -l auditeur
ls -la /root/audit
```

**Réponse :**
1. `groupadd -g 4000` crée le groupe audit avec le GID 4000.
2. `useradd -u 4001 -G audit` crée auditeur avec l'UID 4001 et audit comme groupe secondaire ; `chpasswd` lui donne le mot de passe.
3. L'ajout au groupe `wheel` lui donne le droit d'utiliser sudo (ligne `%wheel ALL=(ALL) ALL` de `/etc/sudoers`).
4. `chage -M 30` : le mot de passe expire tous les 30 jours ; `-m 3` : il ne peut pas être changé avant 3 jours.
5. `chage -E 2026-12-31` : le compte expire le 31 décembre 2026.
6. `chage -d 0` force le changement du mot de passe à la première connexion ; cette commande doit être lancée après `chpasswd`, qui remet la date du dernier changement au jour même.
7. `find /` cherche dans tout le système les fichiers ordinaires (`-type f`) de karim et `-exec cp {} /root/audit/ \;` copie chacun d'eux dans `/root/audit/`, créé avant avec `mkdir -p`. Les erreurs sont masquées avec `2>/dev/null`.

---
