# frenchy-clavier

Une disposition AZERTY taillée pour le français, l'anglais et le code.

**[frenchy-clavier.azade.dev](https://frenchy-clavier.azade.dev)** — la disposition en ISO et en ANSI, ce qui change par rapport à l'AZERTY, et un testeur qui l'applique dans le navigateur sans rien installer.

## Pourquoi

- **Français et anglais.** Bépo n'est pas adapté : il optimise le français seul, et il faut tout réapprendre.
- **Vraiment français pour les accents.** `à è é ù ç` en accès direct, `À È É Ù Ç` sur AltGr+Maj de leur propre touche, les autres majuscules accentuées par les touches mortes.
- **Basculer en anglais avec les chiffres**, sans avoir besoin des accents. AltGr+Verr. maj. verrouille la rangée des chiffres.
- **Raccourcis de code**, pour VS Code comme pour Vim : `{ } [ ] < > | / \ # @ $ & ~ ^` tous atteignables d'une main.
- **AltGr facile.** Les symboles de code sont sur la main gauche, le pouce droit tient AltGr.
- **Facile à mémoriser pour un humain.** Ça reste de l'AZERTY : les lettres ne bougent pas.
- **Moins de stats, plus d'humain.** Aucune lettre n'a été déplacée pour gagner un millimètre.
- **Rapprocher les caractères qui se ressemblent.** `à è é` ensemble, `_ - +` ensemble, `« »` juste sous `< >`, l'accent grave et sa touche morte sur la touche du tiret.
- **Adapté ISO, ANSI ou Mac.** L'ISO est la disposition par défaut, c'est le clavier de la plupart des Français : la touche à droite de la rangée du milieu devient un second Entrée, et `#` avec sa barre oblique inverse partent sur la touche supplémentaire à gauche. `kb_variant = "ansi"` pour un clavier américain.

## Ce que ça donne

Quatre niveaux par touche : base, Maj, AltGr, AltGr+Maj.

| | |
|---|---|
| rangée du haut | `@ à è é ( ) ~ ◌̈ ◌̂ * + _ =`, les chiffres sur Maj |
| accents | `à è é` en direct, `ù` sur AltGr+U, `ç` sur AltGr+C, `À È É Ù Ç` sur AltGr+Maj de la même touche, les autres majuscules accentuées par les touches mortes, `◌̈ ◌̂` sur les touches 7 et 8, `◌̀` avec le tiret et `◌́` avec la barre oblique |
| quatrième niveau | AltGr+Maj porte les majuscules accentuées, `Æ Œ ½ £ ≤ ≥` et les deux touches mortes. Le site ne le dessine pas par défaut, la feuille A4 le montre toujours |
| code | `( )` en direct, `' "` sur la touche à droite de M, `` ` `` sur Maj+`-`, `/ |` à droite de P, `{ }` sur AltGr+`(` `)`, `[ ]` sur AltGr+R T, `< >` sur AltGr+F G |
| ponctuation | `. ? , : ' / # - _ =` en direct, `• ! · ; \ | " ^` sur Maj, `&` sur AltGr+É |
| typographie | `’ « » ° ± ÷ ×`, l'espace insécable sur AltGr+espace et la fine insécable sur AltGr+Maj+espace |

Le clavier complet, imprimable en A4, est dans `out/imprimer.html` après un `bin/build`. Il montre les quatre niveaux de chaque touche, la couche Compose et la liste des niveaux encore libres.

Le site montre la disposition sur un clavier ISO ou ANSI, grise ce qui ne change pas par rapport à l'AZERTY, dessine l'AZERTY, l'AZERTY Mac et le QWERTY US pour comparer, et un testeur l'applique dans le navigateur sans rien installer.

### Verr. maj.

Verr. maj. verrouille les majuscules, comme partout. Maj + Verr. maj. est la touche Compose. AltGr + Verr. maj. éteint Verr. num., et la rangée des chiffres passe sur son niveau Maj : les chiffres en direct, les accents à un Maj. Les deux premiers niveaux sont ceux d'Omarchy depuis la 4.5, son option `omarchy:shift_caps_compose`. Le troisième est à nous.

Le verrou des chiffres est Verr. num. lui-même, pas un verrou de plus. Verr. num. allumé, le pavé numérique tape des chiffres et la rangée du haut porte les accents ; éteint, le pavé rend ses flèches et la rangée du haut prend les chiffres. Un seul état, une seule diode, et Hyprland la rapporte déjà : `numLock` dans `hyprctl devices -j`, de quoi écrire `fc#` dans la barre sans rien sonder. C'est le procédé de `level5(level5_lock)`, celui des dispositions Neo, qu'on reprend tel quel.

Ce que ça coûte : la disposition dépend d'un état que le système possède. Omarchy démarre sur `numlock_by_default = true`, donc la session s'ouvre sur les accents. Une session qui démarre Verr. num. éteint s'ouvre sur les chiffres, et AltGr + Verr. maj. remet les accents. La touche Verr. num. d'un clavier externe fait la même bascule que AltGr + Verr. maj.

C'est donc Hyprland qui choisit l'état d'ouverture, pas la disposition : `numlock_by_default = false` dans la section `input` ouvre la session sur les chiffres, `true` sur les accents. Le réglage est lu à la création du clavier, il vaut à la session suivante et pour tous les claviers, pavé numérique compris.

Une disposition installée seule porte les trois : Verr. maj., Compose et le verrou des chiffres. Les actions de la touche sont écrites en clair, comme chez Omarchy : sans elles, le niveau Maj hérite du verrouillage du keysym `Caps_Lock`, et chaque Compose allumerait Verr. maj. Les deux Maj ensemble ne verrouillent plus rien.

Il reste une option à nous, `frenchy:digitlock`, et une seule raison de l'avoir : XKB fusionne les options après les dispositions et toujours sur le groupe 1, donc `omarchy:shift_caps_compose` réécrit la touche Verr. maj. de frenchy sur deux niveaux, et le verrou des chiffres disparaît dès que frenchy est la première disposition. L'option repose la touche entière sur chaque groupe, après le système, et l'ordre des dispositions ne compte plus.

## Installer

### Linux

```bash
linux/install.sh
```

Les fichiers vont dans `~/.config/xkb`, jamais dans `/usr/share`. Les règles sont dans `rules/evdev.post` : depuis libxkbcommon 1.13, un fichier `.post` s'ajoute au premier `rules/evdev` trouvé au lieu de le remplacer. Sous Omarchy, c'est celui de `/etc/xkb`, qui définit `omarchy:shift_caps_compose`. Ailleurs, c'est celui du système. Le `rules/evdev` d'une installation plus ancienne masquerait celui d'Omarchy, donc l'installeur le retire. Un fichier déjà là qui ne parle pas de frenchy est à quelqu'un d'autre : l'installeur le met de côté en `.bak.<date>` et le dit.

Puis, sous Hyprland, dans `~/.config/hypr/input.lua` :

```lua
hl.config({ input = {
  kb_layout = "frenchy,us",
  kb_options = "omarchy:shift_caps_compose,grp:ctrls_toggle,frenchy:digitlock",
} })
```

La première est celle d'Omarchy, mot pour mot : Verr. maj. reste Verr. maj., et Maj + Verr. maj. devient Compose. `kb_options` remplace la valeur d'Omarchy au lieu de s'y ajouter, d'où la liste écrite en entier. Une disposition installée seule n'a besoin d'aucune : elle porte la même touche. Avant Omarchy 4.5, `/etc/xkb` n'a pas encore cette option : libxkbcommon le signale et l'ignore, et `frenchy:digitlock` pose la même touche.

Sans variante, c'est l'ISO. Sur un clavier ANSI, ajouter `kb_variant = "ansi,"` : une variante par disposition, celle du QWERTY reste vide.

`grp:ctrls_toggle` bascule les groupes par les deux Ctrl. L'exemple d'Omarchy bascule par les deux Alt, et `grp:alts_toggle` prend la touche Alt de droite pour ça : sur le groupe frenchy, AltGr ne répond plus et tout le troisième niveau disparaît. Un test le vérifie.

`frenchy:digitlock` repose toute la touche Verr. maj., avec le verrou des chiffres sur AltGr.

### frenchy en premier

L'ordre des deux dispositions n'est pas libre sous Omarchy, et frenchy va devant :

- Hyprland résout les raccourcis écrits en lettres, `SUPER + W` et les siens, sur la première disposition et non sur celle qui est active. Omarchy le dit dans son `input.lua` et ne place le QWERTY devant que pour les dispositions non latines. frenchy devant, ces raccourcis suivent les lettres de l'AZERTY, celles qu'on tape.
- `omarchy system lock` fait `hyprctl switchxkblayout all 0` : chaque verrouillage d'écran ramène le clavier sur la première disposition. Devant, frenchy est celle qui tape le mot de passe.

Les chiffres, eux, ne changent rien : Omarchy attache ses bureaux à `code:10` à `code:19`, des positions et non des keysyms, donc les chiffres sur Maj ne leur coûtent rien.

### L'indicateur dans la barre

Hyprland rapporte le verrou, mais ne l'annonce pas : `numLock` est dans `hyprctl devices -j`, aucun événement ne dit qu'il vient de changer. Une barre qui veut suivre la bascule sans interroger Hyprland en boucle fait lever l'événement par la touche elle-même, dans `~/.config/hypr/bindings.lua` :

```lua
hl.bind("Caps_Lock", hl.dsp.event("digitlock"), { non_consuming = true, release = true, ignore_mods = true })
hl.bind("Num_Lock", hl.dsp.event("digitlock"), { non_consuming = true, release = true, ignore_mods = true })
```

`Caps_Lock` est ce que donne Verr. maj. sans modificateur, et c'est là-dessus que Hyprland résout ses raccourcis (`Num_Lock` couvre le Verr. num. d'un clavier externe). L'événement part donc aussi pour Verr. maj. et pour Compose, et l'indicateur relit alors un état qui n'a pas bougé. Les trois options comptent : `non_consuming`, sans quoi la touche n'atteint plus le verrou qu'elle est là pour bouger ; `release`, parce que XKB ne fixe le verrou qu'une fois la touche relâchée, et qu'une lecture faite à l'appui rend toujours la même valeur ; `ignore_mods`, parce que AltGr est lâchée la première et que Hyprland exige sinon au relâchement les modificateurs de l'appui. L'événement part avant que Hyprland ne passe la touche à XKB, donc l'indicateur attend quelques dizaines de millisecondes avant de lire `numLock`.

Sous Omarchy, le widget de disposition se personnalise en clonant celui du shell :

```bash
omarchy plugin clone omarchy.keyboard-layout
omarchy bar move <utilisateur>.keyboard-layout --section centerEnd --after omarchy.elsewhen
```

Dans `~/.config/omarchy/plugins/<utilisateur>.keyboard-layout/` :

- **`KeyboardLayoutModel.js`** — ajouter les périphériques qui ne se frappent pas (`-headphone`, `-mic`, `-hdmi`, `-extra-buttons`) à `UNTYPED_KEYBOARDS`. Hyprland expose la prise casque (`sof-hda-dsp-headphone`) et les touches spéciales (`thinkpad-extra-buttons`) comme des claviers dont `numLock` ne bouge jamais (figé à `true` avec `numlock_by_default = true`, ou à `false` sur d'autres machines) : un simple `some` ou `every` sur `numLock` casse donc dans l'un ou l'autre cas.
- **`KeyboardLayout.qml`** — écouter l'événement `custom` dont `String(event.data || "").trim() === "digitlock"` et relancer `refresh()` après un `Timer` de ~50 ms ; comparer `numLock` de chaque clavier à la lecture précédente pour suivre le clavier qui vient réellement de basculer (`prevNumLocks` / `numLockKeyboardName`, avec repli sur `kb`) ; afficher `#` sur le libellé (`FC#`) et `· verrou des chiffres` dans l'infobulle quand `layoutFull.startsWith("frenchy-clavier") && !numLockOn`.
- **Recharger le shell** — lancer `omarchy restart shell` après modification : le rechargement à chaud de Quickshell peut garder en cache le `.qml`/`.js` compilé tant que le shell n'est pas redémarré.

### Ce qui reste en QWERTY

La console et l'invite de déverrouillage du disque lisent `XKBLAYOUT` dans `/etc/vconsole.conf`, qu'on ne touche pas : la phrase de passe se tape dans la disposition de l'installation, pas dans frenchy.

### macOS

```bash
macos/install.sh
```

Deux fichiers, un par matériel : ISO pour un MacBook français, ANSI pour un MacBook US. Ils vont dans `~/Library/Keyboard Layouts`, la disposition s'ajoute dans Réglages Système > Clavier > Sources de saisie après une reconnexion.

Option (⌥) joue AltGr. Verr. maj. verrouille les majuscules, comme sous Linux. Un `.keylayout` ne sait rien faire dire à une touche modificatrice, donc Maj + Verr. maj. n'ouvre pas Compose. Le verrou des chiffres non plus : macOS ne montre pas Num Lock aux dispositions, le fichier fige l'état allumé, accents en direct et chiffres sur Maj. Voir `macos/README.md`.

### Windows

Pas encore. Voir `windows/`.

## Modifier la disposition

`layout.yml` est le seul fichier à toucher. Une ligne par touche, quatre niveaux, dans l'ordre base, Maj, AltGr, AltGr+Maj. `""` marque un niveau libre, `<nom>` un keysym brut.

```yaml
  AE02: ["è", "2", "", "È"]
  AC11: ["'", "\"", "`", "<dead_grave>"]
```

```bash
bin/build              # linux/xkb/, macos/*.keylayout et la feuille A4
bin/apply              # installe, et fait recompiler Hyprland et fcitx5 à chaud
bin/test               # les tests
website/bin/static-build  # le site, dans website/build/
```

`bin/apply` n'écrit rien dans la configuration Hyprland : c'est `input.lua` qui choisit frenchy, et `bin/apply` le signale quand la session tourne sur autre chose.

### Hyprland ne recompile pas tout seul

Hyprland compile la disposition une fois, au démarrage de la session, et ne la recompile que si une valeur de la section `input` change vraiment. Réinstaller les fichiers XKB ne suffit donc pas : `hyprctl reload` relit la configuration, n'y voit aucun changement, et garde l'ancienne disposition. `hyprctl keyword` n'aide pas non plus, il n'atteint pas un bloc `input` écrit en Lua.

`hyprctl eval` l'atteint : il exécute du Lua dans la session, sans toucher aux fichiers. `bin/apply` lit `kb_options`, le change, puis le remet, ce qui force la recompilation sans écrire dans `input.lua`. À la main, avec la valeur que donne `hyprctl getoption input:kb_options` :

```bash
hyprctl eval 'hl.config({ input = { kb_options = "" } })'
hyprctl eval 'hl.config({ input = { kb_options = "omarchy:shift_caps_compose,grp:ctrls_toggle,frenchy:digitlock" } })'
omarchy-restart-xcompose
```

fcitx5 garde lui aussi la disposition compilée à son démarrage, et comme son clavier virtuel est le clavier principal de la session, c'est celle-là que reçoivent les applications. `bin/apply` lance donc `omarchy-restart-xcompose` après la recompilation. `xkbcli dump-keymap-wayland` montre ce que la session sert vraiment.

## Ce qui tient la disposition honnête

Les tests ne vérifient pas des goûts, ils vérifient des faits :

- chaque touche de `layout.yml` existe sur chacun des cinq claviers connus ;
- aucune lettre ne bouge par rapport à l'AZERTY, et la liste des touches qui changent est celle qu'on annonce ;
- chaque rangée de chaque clavier fait exactement la largeur de ce clavier ;
- les largeurs du Framework tombent sur des millimètres entiers de son propre pas ;
- la touche ISO supplémentaire n'existe que sur les claviers ISO ;
- les 94 caractères ASCII imprimables sont tous atteignables ;
- les fichiers produits compilent, et le verrou des chiffres est bien celui de Verr. num. ;
- seules les dix touches de chiffres se verrouillent, et Maj rend l'accent d'une rangée verrouillée ;
- la diode de Verr. num. s'éteint quand les chiffres sont verrouillés, c'est tout l'indicateur ;
- installée seule, la disposition porte Verr. maj., Compose sur Maj et le verrou des chiffres sur AltGr ;
- Maj + Verr. maj. ouvre Compose sans allumer Verr. maj., les deux Maj ne verrouillent rien, et seule la touche Verr. maj. entre dans la table du modificateur Lock ;
- l'option d'Omarchy, lue dans une copie de son `/etc/xkb` posée dans `test/omarchy/`, fait perdre le verrou des chiffres, et la nôtre le rend ;
- nos règles n'incluent aucun autre fichier, elles s'ajoutent à celles trouvées en premier, et notre option atteint le groupe frenchy où qu'il soit ;
- `grp:alts_toggle` prend l'AltGr du groupe frenchy, `grp:ctrls_toggle` le laisse ;
- l'option apparaît dans le registre, là où `xkbcli list` et les sélecteurs de disposition vont la chercher ;
- aucun nom de disposition ne porte de virgule, celle qu'un indicateur de barre couperait dans l'événement `activelayout` de Hyprland ;
- les deux `.keylayout` atteignent chaque caractère de la disposition, sans donner deux sens à un code de touche, et chaque état de touche morte sait se terminer ;
- l'ISO d'Apple reçoit `@` et `#` sur les codes que son matériel envoie vraiment.

## Structure

```
layout.yml     la disposition, source unique
compose.yml    les séquences Compose montrées sur la feuille et sur le site
lib/           le générateur
linux/         les fichiers XKB produits (symboles, types, règles), et l'installeur
macos/         les .keylayout produits, et l'installeur, voir le README
windows/       vide, voir le README
website/       le site, une application Rails construite en statique, voir le README
out/           produit par bin/build, hors dépôt
```

## Les claviers connus

`lib/clavier/boards.rb` décrit cinq claviers réels, chacun à ses vraies largeurs. Le site dessine frenchy-clavier sur le Framework, en ISO et en ANSI : un visiteur a l'une ou l'autre forme, pas un modèle. La page Référence dessine l'AZERTY sur le Framework ISO, l'AZERTY Mac sur le MacBook français avec les symboles d'Apple sur ses touches, et le QWERTY US sur le ThinkPad. Fn est à gauche de Ctrl sur tous les PC dessinés, l'ordre du ThinkPad. La feuille A4 prend le Framework ISO.

| | forme | d'où viennent les millimètres |
|---|---|---|
| ThinkPad X1 Carbon Gen 6 | ANSI | millimètres Lenovo, via `pfaion/x1carbon-xkb-geometry` |
| Framework Laptop 13 | ANSI | le fichier CAD que Framework publie, boîtes englobantes des touches |
| Framework Laptop 13 | ISO | idem, l'ISO déduite : Framework ne publie pas ce modèle |
| MacBook, clavier US | ANSI | trois touches mesurées, le reste déduit pour que les rangées ferment |
| MacBook, clavier français | ISO | idem, plus les proportions ISO standard |

Les rangées du Framework ferment à 14,74 u, celles du MacBook à 14,5 u, celles du ThinkPad à 15 u. Chaque clavier porte la source de ses millimètres, et un test refuse un clavier qui n'en a pas.

## Licence

MIT, François Catuhe.
