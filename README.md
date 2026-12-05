# Notebook-Version-perso
# 📚 Lecteur de sources

**Posez des questions à vos propres documents, sans internet.**

Le Lecteur de sources est un outil qui lit vos documents (PDF, Word, textes), retrouve les passages qui répondent à votre question, puis fait rédiger une réponse **citée** par une intelligence artificielle qui tourne **sur votre ordinateur**. Vos fichiers ne quittent jamais votre machine.

Auteur : **Freeman Yao KOUASSI**

---

## ✨ Fonctionnalités

- **Ajout de sources** par glisser-déposer : PDF, Word (.docx), .txt, .md, .html, .csv, ou texte collé
- **Recherche intelligente** dans tous les documents (algorithme BM25, insensible aux accents et aux pluriels)
- **Réponses rédigées par une IA locale** (via [Ollama](https://ollama.com)), affichées au fur et à mesure
- **Citations cliquables** : chaque affirmation renvoie au passage exact (ex. `2.14` = source n° 2, passage 14), avec le numéro de page pour les PDF
- **Feuilletage approfondi** : l'IA propose des synonymes et termes techniques (en français et en anglais) pour relancer la recherche avant de répondre
- **Mode strict** par défaut : réponse uniquement à partir des sources ; option pour autoriser des compléments signalés « (hors sources) »
- **Mode sans IA** : si Ollama n'est pas lancé, l'outil affiche les phrases des sources les plus proches de la question
- **Lecteur de document** intégré, avec recherche et passage surligné
- **Sources conservées** dans le navigateur d'une session à l'autre
- **Thème clair / sombre** automatique
- **Un seul fichier HTML** (~2 Mo), sans installation ni connexion

---

## 📁 Contenu

| Fichier | Rôle |
|---|---|
| `Lecteur de sources.html` | L'outil complet, prêt à l'emploi |
| `1 - Installer IA locale.bat` | Installation automatique d'Ollama et d'un modèle (Windows) |
| `GUIDE.md` | Guide détaillé : installation, utilisation, problèmes fréquents, construction pas à pas |
| `src.html` | Gabarit source (sans les bibliothèques) |
| `build.py` | Script qui assemble `src.html` + bibliothèques en un seul fichier |

---

## 🚀 Démarrage rapide (Windows)

### 1. Installer l'IA locale — une seule fois, avec internet

Double-cliquez sur **`1 - Installer IA locale.bat`**, puis choisissez un modèle :

| Choix | Modèle | Taille | Pour quel ordinateur |
|---|---|---|---|
| 1 | `qwen3:4b` | ~2,5 Go | PC portable ordinaire (8 Go de RAM) — **conseillé** |
| 2 | `qwen3:8b` | ~5 Go | 16 Go de RAM |
| 3 | `mistral-small` | ~14 Go | PC puissant, excellent en français |

> Si Windows affiche « Windows a protégé votre ordinateur » : **Informations complémentaires** → **Exécuter quand même**.

### 2. Utiliser l'outil — sans internet

1. Ouvrez **`Lecteur de sources.html`** (Edge ou Chrome).
2. Glissez vos documents dans **Ajouter des sources**.
3. Posez votre question et appuyez sur **Entrée**.
4. Cliquez sur une citation pour voir le passage d'origine.

Le badge en haut à droite indique si l'IA locale est prête.

---

## 🛠️ Installation manuelle (macOS, Linux ou Windows)

```bash
# 1. Installer Ollama : https://ollama.com/download

# 2. Télécharger un modèle
ollama pull qwen3:4b

# 3. Autoriser la page locale à parler à Ollama
#    Windows :  setx OLLAMA_ORIGINS "*"
#    macOS   :  launchctl setenv OLLAMA_ORIGINS "*"
#    Linux   :  ajouter Environment="OLLAMA_ORIGINS=*" au service ollama

# 4. Redémarrer Ollama, puis ouvrir « Lecteur de sources.html »
```

> `OLLAMA_ORIGINS=*` reste sûr pour un usage personnel : Ollama n'écoute que sur votre ordinateur (`127.0.0.1`).

---

## 🧠 Comment ça marche

```
Documents ──► Extraction du texte ──► Découpage en passages (~900 caractères)
                (pdf.js, mammoth)              │
                                               ▼
Question ──► Recherche BM25 ──► Meilleurs passages ──► IA locale (Ollama)
                  ▲                                        │
                  └── mots-clés proposés par l'IA ◄────────┤ (feuilletage approfondi)
                                                           ▼
                                         Réponse rédigée + citations [2.14]
```

C'est le principe du **RAG** (*Retrieval-Augmented Generation*) : on retrouve d'abord les bons passages, puis l'IA rédige à partir d'eux seuls. Cela limite fortement les inventions.

---

## 🧰 Technologies

- **HTML / CSS / JavaScript**, sans framework
- [**pdf.js**](https://mozilla.github.io/pdf.js/) 3.11.174 (Mozilla) : lecture des PDF
- [**mammoth.js**](https://github.com/mwilliamson/mammoth.js) 1.6.0 : lecture des fichiers Word
- [**Ollama**](https://ollama.com) : exécution locale des modèles d'IA (API `/api/chat` et `/api/tags`)
- **IndexedDB** : stockage des sources dans le navigateur

---

## 🔧 Reconstruire le fichier

```bash
# Récupérer les bibliothèques (Node.js requis)
npm pack pdfjs-dist@3.11.174 mammoth@1.6.0
# Décompresser les archives, puis :
python build.py
```

`build.py` insère les trois bibliothèques dans `src.html` et produit `Lecteur de sources.html`. Le détail complet de chaque étape se trouve dans **`GUIDE.md`**.

---

## ⚠️ Limites connues

- Les **PDF scannés** (images sans texte) ne sont pas lus : il faut un OCR au préalable.
- Les anciens fichiers **.doc** ne sont pas pris en charge : enregistrez-les en .docx ou PDF.
- Les sources sont liées au **navigateur** et à l'**emplacement du fichier** : changer l'un ou l'autre donne une étagère vide.
- Sur un PC sans carte graphique dédiée, une réponse prend **10 à 60 secondes**.
- La qualité des réponses dépend du modèle choisi : les petits modèles sont moins précis.

---

## 🗺️ Pistes d'évolution

- [ ] OCR hors ligne des PDF scannés (Tesseract.js)
- [ ] Recherche sémantique par *embeddings* (`nomic-embed-text` via Ollama)
- [ ] Export des réponses avec références (PDF / LaTeX)
- [ ] Plusieurs étagères (ex. « Thèse », « Stage »)
- [ ] Application de bureau (Electron ou Tauri)

---

## 📄 Licence

À définir par l'auteur (par exemple MIT). Les bibliothèques incluses gardent leur licence : pdf.js (Apache 2.0), mammoth.js (BSD 2-Clause).
