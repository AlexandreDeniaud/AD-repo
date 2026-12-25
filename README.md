# AD Repository

Dépôt Kodi (Python 3 / Kodi 20–21+) hébergeant l'écosystème **KStream**, **ReplayTV**, **NextEp** et **SubStream**.

* **URL de la source Kodi :** `https://alexandredeniaud.github.io/AD-repo/`
* **Dernière publication :** 2026-12-25 18:42

---

## Installation sur Kodi (sans clé USB)

1. Ouvre **Paramètres → Gestionnaire de fichiers → Ajouter une source**.
2. Saisis exactement : `https://alexandredeniaud.github.io/AD-repo/` et nomme-la `AD-repo`.
3. Va dans **Extensions → Installer depuis un fichier Zip** (autorise les sources inconnues si demandé).
4. Sélectionne `AD-repo` puis installe **`repository.ad-1.0.4.zip`**.
5. Va dans **Installer depuis un dépôt → AD Repository** pour installer ou mettre à jour les extensions.

---

## Extensions disponibles

| Extension | Version | Licence | Archive | Changelog | Taille | SHA-256 | Description |
| :--- | :---: | :---: | :--- | :---: | :---: | :--- | :--- |
| `repository.ad` | **v1.0.4** | `MIT` | [repository.ad-1.0.4.zip](repository.ad-1.0.4.zip) | [changelog](repository.ad/changelog-1.0.4.txt) | 203.7 Ko | `84f62575de6fdf93...` | Dépôt Kodi officiel AD (installation et mises à jour automatiques). |
| `plugin.video.kstream` | **v1.0.8** | `GPL-3.0-only` | [plugin.video.kstream-1.0.8.zip](plugin.video.kstream/plugin.video.kstream-1.0.8.zip) | [changelog](plugin.video.kstream/changelog-1.0.8.txt) | 4577.9 Ko | `8295c1623f7c96fd...` | Streaming VOD & séries avec résolveur multi-sources, circuit-breaker et pont NextEp. |
| `service.nextep` | **v1.8.14** | `GPL-3.0-or-later` | [service.nextep-1.8.14.zip](service.nextep/service.nextep-1.8.14.zip) | [changelog](service.nextep/changelog-1.8.14.txt) | 266.5 Ko | `55ec0697fbad7ffe...` | Enchaînement automatique d'épisodes (KStream, ReplayTV, médiathèque), Skip Intro et Mode nuit. |
| `plugin.video.replaytv` | **v1.1.4** | `GPL-2.0-or-later` | [plugin.video.replaytv-1.1.4.zip](plugin.video.replaytv/plugin.video.replaytv-1.1.4.zip) | [changelog](plugin.video.replaytv/changelog-1.1.4.txt) | 823.4 Ko | `74af4454fa63fe70...` | Direct TV & Replay optimisé FR + Portugal (RTP 1/2/3, SIC, TVI), EPG et IPTV Manager. |
| `service.subtitles.substream` | **v1.2.2** | `GPL-3.0-or-later` | [service.subtitles.substream-1.2.2.zip](service.subtitles.substream/service.subtitles.substream-1.2.2.zip) | [changelog](service.subtitles.substream/changelog-1.2.2.txt) | 290.8 Ko | `7bd465c858903b5b...` | Sous-titres multi-sources (Addic7ed, OpenSubtitles, Sous-Titres.eu, MovieSubtitles, Subtitlecat) pour Kodi, KStream et ReplayTV. |

---

## Licences

Chaque extension embarque son propre fichier de licence (`LICENSE` / `license.txt`) et sa balise `<license>` dans `addon.xml`, dans le respect des licences des projets amont :

* **`repository.ad`** : `MIT`
* **`plugin.video.kstream`** : `GPL-3.0-only`
* **`service.nextep`** : `GPL-3.0-or-later`
* **`plugin.video.replaytv`** : `GPL-2.0-or-later`
* **`service.subtitles.substream`** : `GPL-3.0-or-later`

Les scripts d'infrastructure du dépôt (`publish_ad_repo.py`, `backup_kodi_local.py`) sont distribués sous licence **MIT**.

---

## Maintenance & Publication

Ce dépôt est généré et audité automatiquement (intégrité ZIP, AST Python 3.8, XML, JSON, balise `<license>`, dimensions `icon.png` / `fanart.jpg`) via `publish_ad_repo.py`.
