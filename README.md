
# 📖 Quran Recitation Correction System — Riwaya Warsh

> Application mobile **Flutter** qui écoute la récitation de l'utilisateur, la transcrit avec un modèle **Whisper fine-tuné sur la riwaya Warsh**, et indique **mot par mot** les erreurs commises.

**Mini-projet — ESI Sidi-Bel-Abbès — Année universitaire 2025-2026**

Hallalbi Nafissa · Mehda Nesrine · Messaoudi Riham · Khelladi Alaa · Refsi Aya Sirine

---

## 🎯 Pourquoi ce projet ?

La riwaya **Warsh 'an Nafi'** est la plus utilisée en Algérie, au Maroc, en Tunisie, en Libye, en Mauritanie et au Sénégal. Pourtant, elle n'a presque aucune ressource numérique : pas d'application dédiée, pas de dataset, pas de modèle IA. La riwaya Hafs, elle, est très bien équipée.

Notre projet comble ce vide avec un « professeur de Coran » disponible à tout moment.

## 📱 Aperçu de l'application

![Écran d'analyse de la récitation](assets/screenshots/verify_screen.jpg)

*Capture de l'application Flutter terminée — écran d'analyse (Sourate Al-Fātiḥah) : score de précision, mots corrects/incorrects, récitation mot par mot et message de feedback.*

| Écran | Rôle |
|-------|------|
| `SurahListScreen` | Choisir une sourate |
| `RecordScreen` | Enregistrer la récitation (minuteur, animation, waveform) |
| `VerifyScreen` | Analyse mot par mot + score de précision |

---

## 🧠 Architecture globale

```
┌──────────────────┐   audio WAV + sourate + position   ┌───────────────────────────┐
│   App Flutter    │ ─────────────────────────────────► │  Backend FastAPI (Colab)  │
│  (Android / iOS) │                                    │  exposé via ngrok (HTTPS) │
│                  │ ◄───────────────────────────────── │                           │
│  RecordScreen    │      JSON : états des mots,        │  Whisper-medium fine-tuné │
│  VerifyScreen    │      score, position suivante      │  + comparaison mot à mot  │
└──────────────────┘                                    └───────────────────────────┘
```



---
🔌 Comment l'IA est utilisée dans l'application
L'utilisateur choisit une sourate.
Il appuie sur le bouton d'enregistrement et récite à voix haute.
L'audio est envoyé automatiquement au serveur qui héberge le modèle.
Le modèle transcrit la récitation et la compare au texte Warsh correct.
L'application affiche le résultat : chaque mot est marqué correct (vert) ou incorrect (rouge), avec le score de précision.
▶️ Utilisation
Lancer le serveur du modèle (notebook Colab) et copier l'URL générée dans la configuration de l'application.
Installer les dépendances : flutter pub get
Lancer l'application : flutter run
Autoriser l'accès au micro, puis choisir une sourate et commencer à réciter.


## 🤖 Le modèle IA

| Élément | Valeur |
|---------|--------|
| Modèle de base | `openai/whisper-medium` (769M paramètres) |
| Fine-tuning | Hugging Face Transformers, Google Colab (T4 16 Go, fp16) |
| Dataset | 879 audios (703 train / 176 val), 3 récitateurs Warsh, 29 sourates |
| Hyperparamètres | LR 1e-5, batch effectif 32, 600 étapes max |
| Meilleur checkpoint | **checkpoint-200** |
| **WER** | **4.79 %** (contre ~30–50 % avant fine-tuning) |

### Pourquoi Whisper Medium ?
`tiny`, `base` et `small` sont trop faibles en arabe coranique ; `large-v3` fait de l'overfitting sur seulement 879 échantillons.

### Dataset
- **Audio** : everyayah.com (Abdul Basit, Ibrahim Al-Dosary, Yassin Al-Jazaery).
- **Texte Warsh** : `islam.js` (npm), vérifié avec l'API Quranpedia (Mushaf ID=4).
- **Nettoyage** : normalisation arabe (tashkeel, marques Warsh, alef) et réalignement de 87 lignes via `SequenceMatcher` (similarité moyenne 93,9 %).
- **Leçon apprise** : l'approche « un audio par mot » a échoué (mots fusionnés ou désordonnés). Nous sommes passés à **un audio par ayah**.

---



## 🛠️ Technologies

Flutter · Python · FastAPI · uvicorn · ngrok · Whisper (Hugging Face) · librosa · rapidfuzz · Google Colab · Google Drive · islam.js · Quranpedia API · everyayah.com

---

<img width="500" height="800" alt="image" src="https://github.com/user-attachments/assets/5fe31b08-12fc-4bb4-8b33-bd4641444820" />


