# Semaine 1 — Socle système & QEMU

Objectif : une VM QEMU ARM64 qui démarre jusqu'à un shell BusyBox, **sans kernel panic**.

| Composant | Version / choix |
|---|---|
| Hôte | Debian 13 |
| Toolchain | Bootlin `aarch64--glibc--stable-2026.08-1` (préfixe `aarch64-buildroot-linux-gnu-`) |
| Noyau | Linux 7.3.8 (stable), `allnoconfig` + options minimales, sans modules |
| BusyBox | 1.36.1 (stable), `allnoconfig` + `busybox.fragment`, **statique** |
| Démarrage | initramfs `cpio.gz` + script `/init` |
| Émulation | `qemu-system-aarch64`, machine `virt`, CPU `cortex-a57` |

---

## 0. Paquets (Debian 13)

```sh
sudo apt update
sudo apt install -y build-essential bc bison flex bzip2 xz-utils wget git \
    libncurses-dev libelf-dev libssl-dev cpio file qemu-system-arm qemu-user
```

## 1. Toolchain Bootlin aarch64 glibc

```sh
mkdir -p ~/toolchains
tar -xf aarch64--glibc--stable-2026.08-1.tar.xz -C ~/toolchains
cd ~/toolchains/aarch64--glibc--stable-2026.08-1
./relocate-sdk.sh
echo 'export PATH=$HOME/toolchains/aarch64--glibc--stable-2026.08-1/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```

Préfixe des outils : **`aarch64-buildroot-linux-gnu-`** (et non `arm-...-gnueabihf-`, qui désigne une toolchain ARM 32 bits).

**Contrôle :**

```sh
cd ~
echo '#include <stdio.h>
int main(){ printf("Hello\n"); return 0; }' > hello.c
aarch64-buildroot-linux-gnu-gcc -static hello.c -o hello
file hello            # ARM aarch64, statically linked
qemu-aarch64 ./hello  # Hello
rm hello hello.c
```

Sans `-static`, le binaire est `dynamically linked` et ne pourra pas s'exécuter sur la cible (pas de `/lib`).

## 2. Variables d'environnement

```sh
mkdir -p ~/tp-arm64 && cd ~/tp-arm64
cat > env.sh <<'EOF'
export TP=$HOME/tp-arm64
export ARCH=arm64
export CROSS_COMPILE=aarch64-buildroot-linux-gnu-
export LINUX_SRC=$TP/linux-7.3.8
export LINUX_BUILD=$TP/build/linux
export BB_SRC=$TP/busybox-1.36.1
export BB_BUILD=$TP/build/busybox
export ROOTFS=$TP/rootfs
export INITRAMFS=$TP/initramfs.cpio.gz
EOF
. ./env.sh
```

> **À chaque nouveau terminal :** `. ~/tp-arm64/env.sh`
> **Jamais `sudo make`** : `sudo` efface `ARCH`, `CROSS_COMPILE` et le `PATH`.

## 3. Noyau Linux minimal

### 3.1 Sources

```sh
cd $TP
wget https://cdn.kernel.org/pub/linux/kernel/v7.x/linux-7.3.8.tar.xz
tar -xf linux-7.3.8.tar.xz
```

### 3.2 Configuration minimale

On part de `allnoconfig` (tout désactivé) et on n'active que le nécessaire :

```sh
cd $LINUX_SRC
make O=$LINUX_BUILD allnoconfig
scripts/config --file $LINUX_BUILD/.config \
  -d MODULES \
  -e BLK_DEV_INITRD -e RD_GZIP \
  -e BINFMT_ELF -e BINFMT_SCRIPT \
  -e PRINTK -e TTY \
  -e SERIAL_AMBA_PL011 -e SERIAL_AMBA_PL011_CONSOLE \
  -e PROC_FS -e SYSFS -e DEVTMPFS -e DEVTMPFS_MOUNT -e TMPFS \
  -e NET -e INET -e UNIX -e PACKET \
  -e VIRTIO_MENU -e VIRTIO_MMIO -e NETDEVICES -e NET_CORE -e VIRTIO_NET
make O=$LINUX_BUILD olddefconfig
```

| Option | Rôle |
|---|---|
| `MODULES` désactivé | noyau « statique » : tout est dans l'image, pas de `/lib/modules` |
| `BLK_DEV_INITRD`, `RD_GZIP` | lire l'initramfs compressé en gzip |
| `BINFMT_ELF`, `BINFMT_SCRIPT` | exécuter BusyBox et le script `#!/bin/sh` |
| `SERIAL_AMBA_PL011` + `_CONSOLE` | console série de QEMU virt (`ttyAMA0`) |
| `PROC_FS`, `SYSFS`, `DEVTMPFS`, `TMPFS` | `/proc`, `/sys`, `/dev`, `/tmp` |
| options réseau | préparent la semaine 2 (VirtIO-net) |



### 3.3 Compilation

```sh
make O=$LINUX_BUILD -j$(nproc) Image
file $LINUX_BUILD/arch/arm64/boot/Image   # Linux kernel ARM64 boot executable Image
```

### 3.4 Test du noyau seul (panic attendu)

```sh
qemu-system-aarch64 -M virt -cpu cortex-a57 -m 512M -nographic \
  -kernel $LINUX_BUILD/arch/arm64/boot/Image -append "console=ttyAMA0"
```

Résultat : `Kernel panic - VFS: Unable to mount root fs` → normal, il n'y a pas encore de système de fichiers.
Quitter QEMU : **Ctrl+A puis X**.

## 4. BusyBox statique et minimale

### 4.1 Sources

```sh
cd $TP
wget https://busybox.net/downloads/busybox-1.36.1.tar.bz2
tar -xjf busybox-1.36.1.tar.bz2
mkdir -p $BB_BUILD
```

### 4.2 Fichier d'options

```sh
cat > $TP/busybox.fragment <<'EOF'
CONFIG_STATIC=y
CONFIG_USE_BB_PWD_GRP=y
CONFIG_BUSYBOX=y
CONFIG_LONG_OPTS=y
CONFIG_SHOW_USAGE=y
CONFIG_ASH=y
CONFIG_SH_IS_ASH=y
CONFIG_BASH_IS_NONE=y
CONFIG_ASH_JOB_CONTROL=y
CONFIG_ASH_ECHO=y
CONFIG_ASH_PRINTF=y
CONFIG_ASH_TEST=y
CONFIG_FEATURE_SH_MATH=y
CONFIG_FEATURE_EDITING=y
CONFIG_FEATURE_TAB_COMPLETION=y
CONFIG_CTTYHACK=y
CONFIG_SETSID=y
CONFIG_CAT=y
CONFIG_CHMOD=y
CONFIG_CHOWN=y
CONFIG_CP=y
CONFIG_DATE=y
CONFIG_DF=y
CONFIG_ECHO=y
CONFIG_GREP=y
CONFIG_HEAD=y
CONFIG_ID=y
CONFIG_LN=y
CONFIG_LS=y
CONFIG_MKDIR=y
CONFIG_MV=y
CONFIG_PRINTF=y
CONFIG_RM=y
CONFIG_SED=y
CONFIG_SLEEP=y
CONFIG_SYNC=y
CONFIG_TAIL=y
CONFIG_TEST=y
CONFIG_TOUCH=y
CONFIG_UNAME=y
CONFIG_WC=y
CONFIG_VI=y
CONFIG_CLEAR=y
CONFIG_MOUNT=y
CONFIG_UMOUNT=y
CONFIG_DMESG=y
CONFIG_FREE=y
CONFIG_HOSTNAME=y
CONFIG_KILL=y
CONFIG_PS=y
CONFIG_TOP=y
CONFIG_UPTIME=y
CONFIG_HALT=y
CONFIG_POWEROFF=y
CONFIG_REBOOT=y
CONFIG_SYSLOGD=y
CONFIG_LOGGER=y
CONFIG_IFCONFIG=y
CONFIG_FEATURE_IFCONFIG_STATUS=y
CONFIG_ROUTE=y
CONFIG_PING=y
CONFIG_NETSTAT=y
CONFIG_WGET=y
CONFIG_UDHCPC=y
CONFIG_UDHCPC_DEFAULT_SCRIPT="/usr/share/udhcpc/default.script"
CONFIG_UDHCPC_DEFAULT_INTERFACE="eth0"
CONFIG_HTTPD=y
CONFIG_FEATURE_HTTPD_CGI=y
CONFIG_FEATURE_HTTPD_CONFIG_WITH_SCRIPT_INTERPR=y
CONFIG_FEATURE_HTTPD_SET_REMOTE_PORT_TO_ENV=y
CONFIG_FEATURE_HTTPD_SETUID=y
CONFIG_FEATURE_HTTPD_ACL_IP=y
CONFIG_FEATURE_HTTPD_BASIC_AUTH=y
EOF
```

Notes :
- `CONFIG_USE_BB_PWD_GRP` : avec glibc en statique, `getpwnam()` a besoin des bibliothèques NSS (absentes sur la cible) ; BusyBox lit alors `/etc/passwd` elle-même.
- `CONFIG_FEATURE_HTTPD_BASIC_AUTH` : contourne un bug de la 1.36.1 (sans elle, `/` répond 404 dès que le CGI est actif).

### 4.3 Configuration (dans cet ordre)

```sh
cd $BB_SRC
make mrproper
make O=$BB_BUILD distclean
make O=$BB_BUILD allnoconfig

grep '^CONFIG_' $TP/busybox.fragment | while read -r l; do
  s=${l%%=*}
  sed -i "/^$s=/d; /^# $s is not set/d" $BB_BUILD/.config
  echo "$l" >> $BB_BUILD/.config
done
yes "" | make O=$BB_BUILD oldconfig > /dev/null
```

**Contrôle obligatoire avant de compiler :**

```sh
grep -E '^CONFIG_(STATIC|ASH|HTTPD)=' $BB_BUILD/.config    # 3 lignes =y
```

> Si `CONFIG_STATIC=y` est absent : **ne pas compiler**. BusyBox serait dynamique et le démarrage échouerait avec `error -2` (voir incident 4).

### 4.4 Compilation et installation

```sh
make O=$BB_BUILD -j$(nproc) busybox
file $BB_BUILD/busybox      # statically linked
ls -lh $BB_BUILD/busybox    # ~1,2 Mo (71 Ko = dynamique = problème)

rm -rf $ROOTFS/bin $ROOTFS/sbin $ROOTFS/usr $ROOTFS/linuxrc
make O=$BB_BUILD CONFIG_PREFIX=$ROOTFS install
```

Les avertissements `discards 'const' qualifier` et `Static linking against glibc, can't use --gc-sections` sont normaux.

## 5. Arborescence et script `/init`

```sh
cd $ROOTFS
mkdir -p proc sys dev tmp etc root var/log
chmod 1777 tmp
```

| Dossier | Rôle |
|---|---|
| `bin`, `sbin`, `usr` | BusyBox et ses liens (créés par `make install`) |
| `proc`, `sys` | points de montage des pseudo-systèmes de fichiers |
| `dev` | rempli par devtmpfs (`/dev/null`, `/dev/ttyAMA0`…), pas de `mknod` |
| `tmp`, `var/log` | fichiers temporaires et journaux |
| pas de `lib` | tout est statique |

```
cat > $ROOTFS/init <<'INIT'
#!/bin/sh
export PATH=/bin:/sbin:/usr/bin:/usr/sbin

mount -t proc     proc     /proc
mount -t sysfs    sysfs    /sys
mount -t devtmpfs devtmpfs /dev
mount -t tmpfs    tmpfs    /tmp

hostname moai
dmesg > /var/log/boot.log

cat << 'EOF'
                        _   _    _ _
 _ __ ___   ___   __ _ (_) (_)  | (_)_ __  _   ___  __
| `_ ` _ \ / _ \ / _` |  | |    | | | '_ \| | | \ \/ /
| | | | | | (_) | (_| |  | |    | | | | | | |_| |>  <
|_| |_| |_|\___/ \____|  |_|    |_|_|_| |_|\____/_/\_\

Welcome to moaï linux
EOF

# PID 1 ne doit jamais se terminer
while true; do
    setsid cttyhack /bin/sh
done
INIT
chmod +x $ROOTFS/init
```

- `chmod +x` obligatoire, sinon `No working init found`.
- `/dev` est monté à la main : `DEVTMPFS_MOUNT` ne s'applique pas à un initramfs.
- La boucle `while true` empêche le `Kernel panic - Attempted to kill init` si on tape `exit`.
- `setsid cttyhack` donne un vrai terminal au shell (Ctrl+C, contrôle des tâches).

## 6. Génération de l'initramfs

```sh
cd $ROOTFS
find . | cpio -o -H newc -R 0:0 > $TP/initramfs.cpio
gzip -9 -f $TP/initramfs.cpio
ls -lh $INITRAMFS            # plusieurs centaines de Ko (32 Ko = BusyBox absente ou dynamique)
zcat $INITRAMFS | cpio -tv | grep -E ' init$| bin/busybox$'
```

- `-H newc` : seul format accepté par le noyau.
- `-R 0:0` : tous les fichiers appartiennent à root.
- L'archive est écrite **en dehors** de `rootfs` pour qu'elle ne s'inclue pas elle-même.

## 7. Démarrage

```sh
qemu-system-aarch64 -M virt -cpu cortex-a57 -m 512M -nographic \
  -kernel $LINUX_BUILD/arch/arm64/boot/Image \
  -initrd $INITRAMFS \
  -append "console=ttyAMA0 rdinit=/init"
```

Pour garder une trace du démarrage, ajouter `2>&1 | tee $TP/boot.log` à la fin.
Quitter QEMU : **Ctrl+A puis X**.

## 8. Tests du livrable

| Dans la VM | Attendu |
|---|---|
| `uname -m` | `aarch64` |
| `ps` | PID 1 = `/bin/sh /init` |
| `mount` | proc, sysfs, devtmpfs, tmpfs |
| `ls /dev` | `console`, `null`, `ttyAMA0` |
| `ls /lib` | erreur : rien de dynamique |
| `head /var/log/boot.log` | messages du noyau |
| `exit` | le shell revient, **pas de kernel panic** |
| `poweroff -f` | arrêt de la VM |

---
# Semaine 2 — Service web, PHP et réseau
 
Objectif : une page PHP dynamique, servie par le `httpd` de BusyBox via **php-cgi statique**, accessible depuis un poste du réseau.
Au démarrage, `/init` configure **automatiquement** la carte réseau VirtIO (DHCP), puis lance `httpd`.
Une page `reseau.php` affiche l'état réseau de la VM (IP, masque, MAC, passerelle, DNS, trafic).
 
Tout ce qui est ajouté cette semaine (php-cgi, `httpd.conf`, `php.ini`, script DHCP, pages web) est **intégré à l'initramfs**.
Les scripts sont volontairement **simples et linéaires** (un seul réseau : celui de QEMU).
 
> Prérequis : semaine 1 terminée (noyau, BusyBox statique, `env.sh`, `$ROOTFS`).
> Toujours commencer par : `. ~/tp-arm64/env.sh`
 
---
 
## 1. Vérifier le noyau (réseau VirtIO)
 
 
## 2. Vérifier BusyBox
 
Le `busybox.fragment` de la semaine 1 contient déjà tout le nécessaire 
 
4 noms attendus. Options httpd utilisées (déjà dans le fragment) :
 
| Option | Rôle |
|---|---|
| `FEATURE_HTTPD_CGI` | exécution de programmes CGI |
| `FEATURE_HTTPD_CONFIG_WITH_SCRIPT_INTERPR` | règle `*.php:/usr/bin/php-cgi` dans `httpd.conf` |
| `FEATURE_HTTPD_SETUID` | `httpd -u www` : abandon des droits root |
| `FEATURE_HTTPD_BASIC_AUTH` | contournement d'un bug 1.36.1 (`/` → 404 quand le CGI est actif) |
| `USE_BB_PWD_GRP` | lecture de `/etc/passwd` sans NSS (glibc statique) |
 
## 3. Compiler php-cgi statique pour ARM64
 
### 3.1 Sources
 
```sh
echo 'export PHP_SRC=$TP/php-8.5.13' >> ~/tp-arm64/env.sh
. ~/tp-arm64/env.sh
cd $TP
wget https://www.php.net/distributions/php-8.5.13.tar.xz
tar -xf php-8.5.13.tar.xz
```
 
### 3.2 Configuration (compilation croisée)
 
```sh
cd $PHP_SRC
./configure \
    --host=aarch64-buildroot-linux-gnu \
    --prefix=/usr \
    --with-config-file-path=/etc \
    --disable-all \
    --enable-cgi \
    --disable-cli \
    --disable-phpdbg \
    --disable-opcache-jit \
    --without-pear \
    CC=aarch64-buildroot-linux-gnu-gcc \
    AR=aarch64-buildroot-linux-gnu-ar \
    RANLIB=aarch64-buildroot-linux-gnu-ranlib \
    CFLAGS="-Os" \
    LDFLAGS="-static"
```
 
| Option | Rôle |
|---|---|
| `--host=...` | compilation croisée vers ARM64 |
| `--with-config-file-path=/etc` | `php-cgi` lit `/etc/php.ini` |
| `--disable-all` | aucune extension optionnelle (ni curl, ni sockets, ni base de données, ni XML) |
| `--enable-cgi --disable-cli --disable-phpdbg` | on ne construit que `php-cgi` |
| `--disable-opcache-jit` | pas de JIT → pas de mémoire inscriptible et exécutable |
| `LDFLAGS=-static` | binaire statique |
 
Extensions restantes : `Core`, `date`, `hash`, `json`, `pcre`, `random`, `Reflection`, `SPL`, `standard`, `uri`, `lexbor`, `OPcache`.
 
### 3.3 Compilation
 
```sh
make -j$(nproc) EXTRA_LDFLAGS_PROGRAM="-all-static"
aarch64-buildroot-linux-gnu-strip sapi/cgi/php-cgi
file sapi/cgi/php-cgi        # ARM aarch64, statically linked
ls -lh sapi/cgi/php-cgi      # environ 10 Mo
```
 
`-all-static` force libtool à produire un exécutable 100 % statique.
Les avertissements `Using 'dlopen' / 'getaddrinfo' / 'getpwnam' in statically linked applications...` sont normaux avec glibc : les fonctions PHP correspondantes (résolution DNS, `dl()`…) ne marcheront pas sur la cible, ce qui ne gêne pas le site.

## Précision
Les binaires sont liés statiquement : la cible ne contient ni bibliothèque partagée, ni chargeur dynamique, ni gestionnaire de paquets. Le système est ainsi minimal, portable de QEMU au Raspberry Pi sans recompilation, et protégé contre les attaques par détournement de bibliothèques (LD_PRELOAD). En contrepartie, toute correction de la libc impose de recompiler les binaires, ce qui est acceptable pour deux exécutables reconstruits par script.
 
### 3.4 Test sur l'hôte (émulation)
 
```sh
qemu-aarch64 sapi/cgi/php-cgi -v
echo '<?php echo 6*7, "\n";' > /tmp/t.php
qemu-aarch64 sapi/cgi/php-cgi -q -n /tmp/t.php     # 42
qemu-aarch64 sapi/cgi/php-cgi -m                    # liste des extensions
```
 
### 3.5 Installation dans le rootfs
 
```sh
mkdir -p $ROOTFS/usr/bin
cp sapi/cgi/php-cgi $ROOTFS/usr/bin/php-cgi
chmod 755 $ROOTFS/usr/bin/php-cgi
```
 
## 4. Fichiers de configuration intégrés à l'initramfs
 
```sh
mkdir -p $ROOTFS/etc $ROOTFS/www $ROOTFS/usr/share/udhcpc
```
 
### 4.1 Utilisateurs : `/etc/passwd` et `/etc/group`
 
```sh
cat > $ROOTFS/etc/passwd <<'EOF'
root:x:0:0:root:/root:/bin/sh
www:x:33:33:www:/www:/bin/false
EOF
cat > $ROOTFS/etc/group <<'EOF'
root:x:0:
www:x:33:
EOF
```
 
Pourquoi : **moindre privilège**. `httpd` ouvre le port 80 en root (obligatoire sous 1024), puis passe en utilisateur `www` (`-u www:www`) ; chaque `php-cgi` hérite de cet utilisateur.
Une faille PHP ne donne donc que les droits de `www` : impossible de modifier le site (fichiers à root, en `644`) ou le système.
 
| Ligne | Nécessaire ? |
|---|---|
| `www:...` | **oui** : `httpd -u www:www` traduit le nom `www` en UID 33 grâce à ces fichiers (sinon `unknown user www`) |
| `root:...` | confort : `ps`, `ls -l`, `id` affichent « root » au lieu de « 0 » |
 
### 4.2 Script DHCP : `/usr/share/udhcpc/default.script`
 
`udhcpc` obtient le bail mais **n'applique rien lui-même** : il appelle ce script et lui fournit `$interface`, `$ip`, `$subnet`, `$router`, `$dns`.
 
```sh
cat > $ROOTFS/usr/share/udhcpc/default.script <<'EOF'
#!/bin/sh
# Lancé par udhcpc. $1 = deconfig, bound ou renew.
# On n'agit que quand une adresse vient d'être attribuée (bound).
[ "$1" = "bound" ] || exit 0
 
ifconfig $interface $ip netmask $subnet
route add default gw $router
echo "nameserver $dns" > /etc/resolv.conf
echo "DHCP : $interface = $ip, passerelle $router, DNS $dns"
EOF
chmod 755 $ROOTFS/usr/share/udhcpc/default.script
```
 
| Ligne | Rôle |
|---|---|
| `[ "$1" = "bound" ] \|\| exit 0` | ne rien faire sauf quand une adresse vient d'être obtenue |
| `ifconfig ...` | applique l'IP et le masque (QEMU : `10.0.2.15` / `255.255.255.0`) |
| `route add default gw ...` | la passerelle (`10.0.2.2`) devient la route par défaut |
| `echo "nameserver ..."` | écrit le DNS (`10.0.2.3`) dans `/etc/resolv.conf` |
 
Simplifications assumées : le renouvellement du bail (`renew`) est ignoré (l'adresse ne change pas), une seule passerelle et un seul DNS (suffisant pour QEMU).
udhcpc trouve ce script tout seul grâce à `CONFIG_UDHCPC_DEFAULT_SCRIPT`.
 
### 4.3 Serveur web : `/etc/httpd.conf`
 
```sh
cat > $ROOTFS/etc/httpd.conf <<'EOF'
# Les fichiers .php sont exécutés par php-cgi
*.php:/usr/bin/php-cgi
EOF
```
 
- `*.php:/usr/bin/php-cgi` : toute demande d'un fichier `.php` est exécutée par php-cgi, et c'est le résultat qui est renvoyé.
- Pas de règle `A:` / `D:` : par défaut tout le monde est autorisé. Avec le NAT de QEMU, toutes les requêtes arrivent de `10.0.2.2`, un filtrage par IP ne servirait à rien (le filtrage se fait sur l'hôte : pare-feu ou `hostfwd=tcp:127.0.0.1:...`).
- Pas de ligne `I:` : la page d'accueil par défaut est `index.html`, qui redirige vers `index.php` (`I:index.php` ne fonctionne pas : httpd choisit l'interpréteur d'après l'URL, et `/` n'a pas d'extension).
 
### 4.4 PHP : `/etc/php.ini`
 
```sh
cat > $ROOTFS/etc/php.ini <<'EOF'
; Obligatoire avec le httpd de BusyBox
cgi.force_redirect = 0
 
; Heure française
date.timezone = Europe/Paris
 
; Sécurité minimale
expose_php = Off
display_errors = Off
disable_functions = exec,passthru,shell_exec,system,proc_open,popen
EOF
```
 
| Ligne | Rôle |
|---|---|
| `cgi.force_redirect = 0` | **indispensable** : sinon « Security Alert! The PHP CGI cannot be accessed directly » |
| `date.timezone` | `date()` affiche l'heure de Paris et non UTC |
| `expose_php = Off` | pas d'en-tête `X-Powered-By` (version de PHP cachée) |
| `display_errors = Off` | aucune erreur PHP affichée aux visiteurs |
| `disable_functions` | PHP ne peut lancer aucune commande système |
 
Pour déboguer une page blanche ou une erreur 500 : passer temporairement `display_errors = On`, régénérer l'initramfs, recharger la page.
 
## 5. Pages web (`/www`)
 
### 5.1 `index.html` : redirige vers la page PHP
 
```sh
cat > $ROOTFS/www/index.html <<'EOF'
<!DOCTYPE html>
<html lang="fr">
<head><meta charset="utf-8"><meta http-equiv="refresh" content="0; url=/index.php"><title>moaï</title></head>
<body><p><a href="/index.php">Accéder au site</a></p></body>
</html>
EOF
```
 
### 5.2 `index.php` : page dynamique
 
```sh
cat > $ROOTFS/www/index.php <<'EOF'
<?php
// Page dynamique : l'heure et le compteur changent à chaque chargement
$fichier = '/tmp/compteur.txt';
$n = (int) @file_get_contents($fichier) + 1;
file_put_contents($fichier, $n);
$nom = htmlspecialchars($_GET['nom'] ?? 'visiteur', ENT_QUOTES, 'UTF-8');
?>
<!DOCTYPE html>
<html lang="fr">
<head><meta charset="utf-8"><title>moaï linux</title></head>
<body>
  <h1>Bonjour <?= $nom ?> !</h1>
  <p>Serveur : <?= php_uname('n') ?> (<?= php_uname('m') ?>), noyau <?= php_uname('r') ?></p>
  <p>PHP <?= PHP_VERSION ?> via <?= php_sapi_name() ?></p>
  <p>Date : <?= date('d/m/Y H:i:s') ?></p>
  <p>Visites : <?= $n ?></p>
</body>
</html>
EOF
```
 
 
### 5.4 `test.php` : page de test en texte brut (pour `curl`)
 
```sh
cat > $ROOTFS/www/test.php <<'EOF'
<?php
header('Content-Type: text/plain');
echo "PHP_OK\n";
echo "sapi=" . php_sapi_name() . "\n";
echo "machine=" . php_uname('m') . "\n";
echo "calcul=" . (6 * 7) . "\n";
echo "methode=" . $_SERVER['REQUEST_METHOD'] . "\n";
if (isset($_POST['msg'])) {
    echo "post=" . $_POST['msg'] . "\n";
}
EOF
chmod 644 $ROOTFS/www/* $ROOTFS/etc/*
```
 
## 6. Nouveau `/init` (réseau automatique + httpd)
 
```sh
cat > $ROOTFS/init <<'EOF'
#!/bin/sh
export PATH=/bin:/sbin:/usr/bin:/usr/sbin
 
# Systèmes de fichiers
mount -t proc     proc     /proc
mount -t sysfs    sysfs    /sys
mount -t devtmpfs devtmpfs /dev
mount -t tmpfs    tmpfs    /tmp
 
hostname moai
echo "Welcome to moaï linux"
 
# Réseau
ifconfig lo 127.0.0.1 up
ifconfig eth0 up
udhcpc -i eth0 -n
 
# Serveur web
httpd -h /www -c /etc/httpd.conf -u www:www
 
# Shell (PID 1 ne doit jamais se terminer)
while true; do
    setsid cttyhack sh
done
EOF
chmod +x $ROOTFS/init
```
 
## Précision
Sans setsid cttyhack, le shell fonctionne, mais il affiche can't access tty; job control turned off, et Ctrl+C ne marche pas : impossible d'interrompre un ping par exemple.


| Ligne | Rôle |
|---|---|
| 4 × `mount` | `/proc`, `/sys`, `/dev`, `/tmp` |
| `ifconfig lo 127.0.0.1 up` | boucle locale (`wget http://127.0.0.1/` depuis la VM) |
| `ifconfig eth0 up` | active la carte VirtIO |
| `udhcpc -i eth0 -n` | demande une IP en DHCP ; reste ensuite en arrière-plan ; `-n` : abandonne après 3 essais au lieu de bloquer le démarrage |
| `httpd ... -u www:www` | démarre le serveur web puis abandonne les droits root |
| `while true` | pas de kernel panic si on tape `exit` |
 
La bannière moaï de la semaine 1 peut remplacer le `echo` (bloc `cat << 'BANNIERE' ... BANNIERE`).
Supervision : pas de `syslogd`, les messages du noyau restent lisibles à tout moment avec `dmesg`, et toute la séquence de démarrage s'affiche sur la console série.
 
## 7. Régénérer l'initramfs
 
```sh
cd $ROOTFS
find . | cpio -o -H newc -R 0:0 > $TP/initramfs.cpio
gzip -9 -f $TP/initramfs.cpio
ls -lh $INITRAMFS     # quelques Mo (php-cgi est inclus)
zcat $INITRAMFS | cpio -t | grep -E '(^|/)(init|usr/bin/php-cgi|etc/httpd.conf|etc/php.ini|etc/passwd|www/reseau.php|usr/share/udhcpc/default.script)$'
```
 
7 lignes attendues.
 
## 8. Démarrer QEMU avec la carte réseau et la redirection de port
 
```sh
qemu-system-aarch64 -M virt -cpu cortex-a57 -m 512M -nographic \
  -kernel $LINUX_BUILD/arch/arm64/boot/Image \
  -initrd $INITRAMFS \
  -append "console=ttyAMA0 rdinit=/init" \
  -netdev user,id=net0,hostfwd=tcp::8080-:80 \
  -device virtio-net-device,netdev=net0
```
 
| Option | Rôle |
|---|---|
| `-netdev user,id=net0` | réseau « user » de QEMU : NAT intégré, serveur DHCP (`10.0.2.15`), passerelle `10.0.2.2`, DNS `10.0.2.3`, sans droits root |
| `hostfwd=tcp::8080-:80` | redirige le port **8080 de la machine qui lance QEMU** (toutes interfaces) vers le **port 80 de la VM** |
| `-device virtio-net-device` | carte VirtIO sur le bus **MMIO** (cohérent avec `CONFIG_VIRTIO_MMIO`, pas de PCI) |
 
Pour n'autoriser que la machine locale : `hostfwd=tcp:127.0.0.1:8080-:80`.
 
Au démarrage, on doit voir à peu près :
 
```
Welcome to moaï linux
udhcpc: started, v1.36.1
udhcpc: broadcasting discover
udhcpc: broadcasting select for 10.0.2.15, server 10.0.2.2
udhcpc: lease of 10.0.2.15 obtained from 10.0.2.2, lease time 86400
DHCP : eth0 = 10.0.2.15, passerelle 10.0.2.2, DNS 10.0.2.3
~ #
```
 
## 9. Tests
 
### Dans la VM
 
| Commande | Attendu |
|---|---|
| `ifconfig eth0` | `inet addr:10.0.2.15` |
| `route -n` | ligne `0.0.0.0  10.0.2.2` (passerelle par défaut) |
| `cat /etc/resolv.conf` | `nameserver 10.0.2.3` |
| `ping -c 2 10.0.2.2` | réponses de la passerelle QEMU |
| `ps` | `httpd` lancé par **`www`**, pas par root |
| `netstat -ltn` | écoute sur `:80` uniquement |
| `wget -qO- http://127.0.0.1/test.php` | `PHP_OK`, `sapi=cgi-fcgi`, `machine=aarch64`, `calcul=42` |
| `dmesg \| tail` | derniers messages du noyau |
 
### Depuis la machine Debian (qui lance QEMU), dans un autre terminal
 
| Commande | Attendu |
|---|---|
| `curl http://127.0.0.1:8080/` | page de redirection vers `index.php` |
| `curl http://127.0.0.1:8080/index.php` | « Bonjour visiteur », le compteur augmente à chaque appel |
| `curl 'http://127.0.0.1:8080/index.php?nom=Alice'` | « Bonjour Alice » |
| `curl 'http://127.0.0.1:8080/index.php?nom=%3Cb%3E'` | `&lt;b&gt;` : HTML échappé (pas de XSS) |
| `curl http://127.0.0.1:8080/reseau.php` | tableau avec `eth0`, `10.0.2.15`, passerelle `10.0.2.2` |
| `curl -d msg=salut http://127.0.0.1:8080/test.php` | `post=salut` |
| `curl -I http://127.0.0.1:8080/test.php` | `200 OK`, **pas** d'en-tête `X-Powered-By` |
| `curl -I http://127.0.0.1:8080/absent.html` | `404 Not Found` |
 
### Depuis un autre poste du réseau (ou depuis Windows)
 
```sh
ip -4 addr          # sur Debian : noter son IP, par exemple 192.168.1.50
```
 
Puis dans un navigateur : `http://192.168.1.50:8080/reseau.php`.
« Votre adresse vue par le serveur » affiche `10.0.2.2` : à cause du NAT de QEMU, la VM ne voit que la passerelle.
Si ça ne marche pas : voir **« Accès depuis l'hôte impossible »** plus bas.
 
### Tests de sécurité
 
Depuis Debian :
 
```sh
curl -s http://127.0.0.1:8080/test.php | grep -c '<?php'    # 0 : le code source n'est jamais renvoyé
curl -s -o /dev/null -w '%{http_code}\n' 'http://127.0.0.1:8080/../../etc/passwd'   # 404
```
 
Dans la VM :
 
```sh
echo '<?php system("id");' > /www/sec.php
wget -qO- http://127.0.0.1/sec.php     # erreur 500 : system() est désactivée
rm /www/sec.php
```
 
---
 
## Dépannage
 
| Symptôme | Cause probable | Vérification / solution |
|---|---|---|
| Pas de `eth0` (`ifconfig -a` ne montre que `lo`) | pilote absent ou mauvaise carte QEMU | `CONFIG_VIRTIO_MMIO=y` et `CONFIG_VIRTIO_NET=y` ; QEMU : `-device virtio-net-device` (et non `virtio-net-pci`) |
| `udhcpc: broadcasting discover` puis abandon | pas de `-netdev` dans QEMU, ou `CONFIG_PACKET` absent | vérifier la commande QEMU et le `.config` |
| IP obtenue mais pas de route / DNS | `default.script` absent ou non exécutable | `ls -l /usr/share/udhcpc/default.script` → `rwxr-xr-x` |
| `httpd` absent de `ps` | erreur au lancement | `httpd -f -vv -h /www -c /etc/httpd.conf -u www:www` pour voir l'erreur |
| `httpd: unknown user www` | `/etc/passwd` absent, ou BusyBox sans `USE_BB_PWD_GRP` (glibc statique) | `cat /etc/passwd` ; option du fragment |
| Le code PHP s'affiche en clair | règle `*.php:` absente | `cat /etc/httpd.conf` |
| Erreur 500 / page blanche | erreur PHP, ou php-cgi absent / non exécutable | `display_errors = On` temporairement ; dans la VM : `echo '<?php echo 1;' > /tmp/t.php; php-cgi -n /tmp/t.php` |
| `Security Alert! The PHP CGI cannot be accessed directly` | `cgi.force_redirect` actif | `cgi.force_redirect = 0` dans `/etc/php.ini` |
| `/` répond 404 | bug BusyBox 1.36.1 sans `BASIC_AUTH` | `CONFIG_FEATURE_HTTPD_BASIC_AUTH=y` |
 
### Accès depuis l'hôte impossible
 
Il y a souvent trois niveaux :
 
```
PC Windows  →  VM Debian (où tourne QEMU)  →  VM BusyBox (moai)
               port 8080 (hostfwd)            port 80 (httpd)
```
 
Tester dans cet ordre et s'arrêter au premier échec :
 
1. **Dans la VM BusyBox** : `ps | grep httpd`, `netstat -ltn` (`:80`), `wget -qO- http://127.0.0.1/test.php` (`PHP_OK`).
   Échec → problème httpd / PHP (tableau ci-dessus).
2. **Sur Debian**, dans un autre terminal :
   ```sh
   ps aux | grep -o 'hostfwd=[^ ]*'      # la redirection est-elle dans la commande QEMU ?
   ss -ltn | grep 8080                   # QEMU écoute-t-il sur 0.0.0.0:8080 ?
   curl http://127.0.0.1:8080/test.php   # PHP_OK ?
   ```
   Pas de `hostfwd` → relancer QEMU avec les options de l'étape 8. `ss` montre `127.0.0.1:8080` → écrire `hostfwd=tcp::8080-:80`.
3. **Depuis Windows / un autre poste** : si `curl` marche sur Debian mais pas depuis Windows, le blocage est entre Windows et la VM Debian :
   - **VirtualBox en NAT** : Paramètres de la VM Debian → Réseau → Avancé → Redirection de ports → règle TCP, port hôte `8080`, port invité `8080` ; puis `http://127.0.0.1:8080/` dans le navigateur Windows.
   - **Mode pont (bridge)** : Debian a une IP du réseau local → `http://IP-de-Debian:8080/`.
   - **VMware en NAT** : Edit → Virtual Network Editor → NAT Settings → Port Forwarding.
   - **Pare-feu sur Debian** : `sudo ufw status` ; si actif : `sudo ufw allow 8080/tcp`.
 
---
 
## Sécurité : limites du httpd de BusyBox (pour le rapport)
 
**Mesures en place**
 
| Mesure | Effet |
|---|---|
| `httpd -u www:www` | le port 80 est ouvert en root, puis httpd et php-cgi tournent en utilisateur `www` (UID 33) |
| fichiers du rootfs à root (`cpio -R 0:0`), `/www` en `644` | une faille PHP ne permet pas de modifier le site |
| `php.ini` | fonctions d'exécution désactivées, `expose_php=Off`, erreurs non affichées |
| `reseau.php` sans `exec` | l'état réseau est lu dans `/proc` et `/sys` au lieu d'appeler `ifconfig` |
| binaires statiques, pas de `/lib`, ni gestionnaire de paquets, ni compilateur | rien à détourner ou à installer |
| un seul service réseau | `netstat -ltn` : uniquement `:80` |
| système en RAM | toute modification disparaît au redémarrage |
 
**Limites et acceptabilité**
 
| Limite | Conséquence | Acceptable ? |
|---|---|---|
| pas de HTTPS | tout circule en clair | TP / réseau isolé : oui. Exposition réelle : **non**, il faut un reverse proxy TLS devant |
| un processus `php-cgi` par requête | lent ; quelques dizaines de requêtes simultanées épuisent la RAM → déni de service facile | quelques utilisateurs : oui ; site public : non |
| pas de limite de débit ni de connexions | aucune protection contre le flood | à compléter par un pare-feu (à ajouter au noyau) |
| gestion CGI simplifiée | interpréteur choisi d'après l'extension de l'URL : `I:index.php` impossible | contournement par `index.html` |
| bug 1.36.1 (`/` → 404 sans `BASIC_AUTH`) | constaté en test | corrigé par l'option |
| pas de virtual hosts, pas de journal d'accès, pas de syslog | supervision limitée à `dmesg` et à la console série | acceptable pour un seul site en TP |
| pas d'`open_basedir` ni d'isolation (chroot / seccomp) de php-cgi | une faille PHP permet de lire tout ce que `www` peut lire | limité par l'utilisateur `www` et l'absence d'outils ; ajouter `open_basedir = /www:/tmp:/proc:/sys:/etc/resolv.conf` pour durcir |
| NAT QEMU : l'adresse réelle du client est masquée (`10.0.2.2`) | filtrage `A:`/`D:` et journaux inutiles | limite du mode « user » ; un pont (bridge/tap) la lèverait |
 
**Conclusion** : exposition acceptable dans le NAT de QEMU ou sur le réseau de l'école pour une démonstration ; pour une exposition réelle, il faudrait au minimum TLS en frontal, un filtrage IP (pare-feu) et une limitation du nombre de connexions.
 
---
 
## À versionner dans le dépôt
 
- `etc/httpd.conf`, `etc/php.ini`, `etc/passwd`, `etc/group`
- `usr/share/udhcpc/default.script`
- `www/` (`index.html`, `index.php`, `reseau.php`, `test.php`)
- le nouveau `init`
- la commande `./configure` de PHP et la commande QEMU (ce README)
 