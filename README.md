# Ma status line Claude Code 🔋🤖📊

Une barre de statut pour [Claude Code](https://claude.com/claude-code) qui affiche en un coup d'œil le contexte, le modèle et ta consommation. Elle utilise [ccstatusline](https://github.com/sirmalloc/ccstatusline).

```
🔋 Ctx: [████░░░░░░░░░░░░] 238k/1.0M (24%)
🤖 Opus 5.5 │ 🧠 high
📊 Q5h: ▓▓▓▓░│░░░░ 45% │ ⏳ R5h: 2hr 10m
📅 Sem: 23% │ 🗓️ Rsem: 1d20h
📂 .../mon-projet
🐙 moi/mon-projet
```

| Ligne | Ce qu'elle montre |
|--|--|
| 🔋 **Ctx** | Remplissage du contexte de la conversation (vert → jaune → rouge) |
| 🤖 🧠 | Modèle utilisé et niveau de réflexion |
| 📊 **Q5h** · ⏳ **R5h** | Quota des 5 dernières heures et temps avant sa remise à zéro |
| 📅 **Sem** · 🗓️ **Rsem** | Quota de la semaine et temps avant sa remise à zéro |
| 📂 | Dossier où tu travailles |
| 🐙 | Dépôt GitHub du dossier |

## Installation (2 minutes)

Il faut [Node.js](https://nodejs.org) et Claude Code.

**1. Installer ccstatusline**

```bash
npm install -g ccstatusline
```

**2. Copier ma configuration**

```bash
mkdir -p ~/.config/ccstatusline
curl -o ~/.config/ccstatusline/settings.json \
  https://raw.githubusercontent.com/pierroossofff/Barre_Conso_Token/main/ccstatusline-settings.json
```

Tu as déjà une config ccstatusline ? Fais une copie avant : `cp ~/.config/ccstatusline/settings.json ~/.config/ccstatusline/settings.json.bak`

**3. Brancher la barre dans Claude Code**

Ouvre `~/.claude/settings.json` et ajoute :

```json
{
  "statusLine": {
    "type": "command",
    "command": "ccstatusline"
  }
}
```

(Si le fichier contient déjà d'autres réglages, ajoute seulement le bloc `"statusLine"` à l'intérieur.)

**4. Relance Claude Code.** C'est tout ✅

## Personnaliser

Lance `ccstatusline` dans un terminal : un éditeur s'ouvre pour changer les lignes, emojis et couleurs. Tout est enregistré dans `~/.config/ccstatusline/settings.json`.

## Si ça ne marche pas

- **Les emojis s'affichent en carrés** : installe une police emoji (par ex. Noto Color Emoji).
- **« invalid config »** : le fichier de config a été mal copié ; recopie-le (étape 2).
- **Rien ne s'affiche** : vérifie que `ccstatusline` est bien trouvé (`which ccstatusline`) et que le bloc `statusLine` est dans `~/.claude/settings.json`.
