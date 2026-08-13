# MELO Reader - Dictionnaires Offline

Ce dépôt héberge le manifeste ainsi que les bases de données SQLite des dictionnaires offline pour l'application **MELO Reader**.

## 📚 Dictionnaires disponibles (Release v2)

| Langue | Identifiant | Fichier | Taille | Empreinte SHA256 |
| :--- | :--- | :--- | :--- | :--- |
| 🇫🇷 **Français** | `fr` | `fr.db` | ~1.08 GB | `a7142a8fb8aa6df77cf995db582b213dd08f6e1c86d4018c3f6a72f8cfd25a9f` |
| 🇬🇧 **English** | `en` | `en.db` | ~428.6 MB | `ce93875cfe362eb85bc3039cbf3ad8261b45779fc8516c47e51111eb3bee8c78` |
| 🇪🇸 **Español** | `es` | `es.db` | ~311.4 MB | `03b623ace475808729d2e0ac0ecd25591761c084804c473b1bd6a5917d55a258` |

---

## 🛠️ Structure & Fichiers

- `dictionary-manifest.json` : Fichier manifeste contenant les métadonnées, URLs de téléchargement et sommes de contrôle SHA256.
- Les fichiers binaires `.db` sont distribués et téléchargeables via la section **Releases / Assets** de ce dépôt.

---

## 🚀 Utilisation dans l'application

L'application MELO Reader interroge la release `v2` pour télécharger le manifeste `dictionary-manifest.json` puis télécharge les bases de données SQLite de chaque langue choisie par l'utilisateur.
