# 🎓 ORIENT'IA - Assistant intelligent d'orientation pédagogique

[![Python](https://img.shields.io/badge/Python-3.9%2B-blue)](https://www.python.org/)
[![CustomTkinter](https://img.shields.io/badge/UI-CustomTkinter-green)](https://customtkinter.tomschimansky.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)

---

## 📋 INFORMATIONS GÉNÉRALES

| Élément | Détail |
|---------|--------|
| **Nom du projet** | orient'IA |
| **Événement** | Hackathon AI Engineering & Machine Learning |
| **Date** | 26-27 Août 2026 |
| **Lieu** | Institut Supérieur Polytechnique de Madagascar (ISPM) |
| **Durée** | 2 jours |
| **Groupe** | [Mandamina] |
| **Membres** | • [RAZANAPARANY Toky Faniriantsoa n 12 IGGLIA5] • [TIANARIMBOLA Andraina n 53 IGGLIA5] • [ANDRIARIMANANA Andy Andrianina n 4 ESIIA5] • [RANOMENJANAHARY Frédéric Emmanuel n 5 ESIIA5]|


## 🎯 Répartition des tâches

| Rôle | Personne | Responsabilités |
|:---|:---:|:---|
| **Chef de projet / Backend** | Andraina | Coordination, API, services, intégration |
| **Machine Learning & Données** | Toky | Modèles, datasets, notebooks, entraînement |
| **Interface & Frontend** | Frédéric | UI CustomTkinter, pages, composants, style |
| **Agent & LLM / Évaluation** | Andy | Agent, LLM, outils, tests, évaluation, documentation |

---

### 👤 Andraina : Chef de projet / Backend

| # | Tâche | Fichier / Emplacement |
|:---|:---|:---|
| 1.1 | Structure du projet | Créer tous les dossiers |
| 1.2 | `app.py` | Point d'entrée |
| 1.3 | `requirements.txt` | Dépendances |
| 1.4 | Base de données SQLite | `db/database.py`, `db/models.py` |
| 1.5 | Services (ML, RAG, Recommendation) | `services/` |
| 1.6 | Configuration | `utils/config.py` |
| 1.7 | Observabilité (logs/traces) | `utils/logger.py` |
| 1.8 | README.md | Documentation |
| 1.9 | Architecture.md | Schéma d'architecture |
| 1.10 | Coordination d'équipe | Suivi des tâches |

---

### 👤 Toky : Machine Learning & Données

| # | Tâche | Fichier / Emplacement |
|:---|:---|:---|
| 2.1 | Dataset 1 - Corpus formations | `data/raw/formations_ispm.csv` |
| 2.2 | Dataset 2 - Profils synthétiques | `data/processed/profils_synthetiques.csv` |
| 2.3 | Dataset 3 - Enquête réelle | `data/survey/profils_reels.csv` |
| 2.4 | Registre des sources | `data/sources/source_registry.csv` |
| 2.5 | Questionnaire d'enquête | `data/survey/questionnaire.md` |
| 2.6 | Registre de collecte | `data/survey/registre_collecte.csv` |
| 2.7 | Script d'entraînement ML | `ml/train.py` |
| 2.8 | Notebook EDA + entraînement | `ml/eda_analysis.ipynb` |
| 2.9 | Modèle entraîné | `ml/models/orientia_model.joblib` |
| 2.10 | Scaler | `ml/models/scaler.joblib` |
| 2.11 | Note limites/biais/risques | `docs/limitations.md` |

---

### 👤 Frédéric : Interface & Frontend (CustomTkinter)

| # | Tâche | Fichier / Emplacement |
|:---|:---|:---|
| 3.1 | Fenêtre principale | `ui/main_window.py` |
| 3.2 | Styles et thèmes | `ui/styles.py` |
| 3.3 | Page Accueil | `ui/pages/accueil.py` |
| 3.4 | Page Profil (6 étapes) | `ui/pages/profil.py` |
| 3.5 | Page Recommandation | `ui/pages/recommandation.py` |
| 3.6 | Page Explorer | `ui/pages/explorer.py` |
| 3.7 | Page Comparer | `ui/pages/comparaison.py` |
| 3.8 | Page Chat | `ui/pages/chat.py` |
| 3.9 | Composants (header, cartes) | `ui/components/` |
| 3.10 | Mention légale dans l'UI | Intégrée dans les pages |

---

### 👤 Andy : Agent & LLM / Évaluation

| # | Tâche | Fichier / Emplacement |
|:---|:---|:---|
| 4.1 | Agent conversationnel | `agents/agent.py` |
| 4.2 | Client LLM (Ollama) | `agents/llm_client.py` |
| 4.3 | Prompts système | `agents/prompts.py` |
| 4.4 | Outils de l'agent | `agents/tools.py` |
| 4.5 | RAG Service | `services/rag_service.py` |
| 4.6 | 32 cas de test | `evaluation/test_cases.json` |
| 4.7 | Script d'évaluation | `evaluation/run_evaluation.py` |
| 4.8 | Résultats d'évaluation | `evaluation/results/results.json` |
| 4.9 | Rapport d'évaluation | `evaluation/results/report.md` |
| 4.10 | Sécurité (refus éthiques) | Intégré dans `agent.py` |
| 4.11 | Vidéo de démonstration (3-5 min) | `docs/demo.mp4` |

---


## 📖 Présentation

**ORIENT'IA** est un assistant intelligent d'orientation pédagogique développé dans le cadre de l'examen de fin d'études de **Master 2 à l'Institut Supérieur Polytechnique de Madagascar (ISPM)**.

Le système permet à un étudiant ou candidat de :
- Renseigner progressivement son profil académique et professionnel
- Explorer les formations disponibles à l'ISPM (IGGLIA, ISAIA, GCA, EMII)
- Obtenir une recommandation personnalisée et argumentée
- Comparer plusieurs parcours
- Poser des questions en langage naturel
- Visualiser les sources utilisées pour chaque réponse
- Distinguer les informations provenant des documents, du modèle ML ou du LLM
- Reconnaître les situations où les informations disponibles ne permettent pas de conclure

**Mention légale :**
> *"ORIENT’IA constitue un outil d’aide à l’orientation. Ses recommandations ne remplacent ni l’avis d’un conseiller pédagogique ni une décision officielle d’admission."*

---

## 🛠️ Stack technique

| Couche | Technologies |
|:---|:---|
| **Langage** | Python 3.9+ |
| **Interface** | CustomTkinter |
| **Machine Learning** | Scikit-learn (Random Forest, XGBoost) |
| **RAG** | TF-IDF, ChromaDB |
| **LLM** | Ollama (llama3.2:1b / qwen2.5:3b) |
| **Base de données** | SQLite |
| **Évaluation** | 32 cas de test automatisés |

---

## 📋 Prérequis

Avant d'installer et d'exécuter ORIENT'IA, assure-toi d'avoir :

| Prérequis | Version minimale | Vérification |
|:---|:---|:---|
| **Python** | 3.9+ | `python --version` |
| **pip** | 20.0+ | `pip --version` |
| **Ollama** | 0.1.0+ | `ollama --version` |
| **RAM** | 4 Go | - |
| **Espace disque** | 2 Go | - |

---

## 🚀 Installation et exécution

### 1. Télécharger le projet

```bash
git clone https://github.com/votre-repo/orientia.git
cd orientia


# 📖 Présentation

python -m venv venv
venv\Scripts\activate

## 📖Installer les dépendances Python

pip install -r requirements.txt

## Installer et configurer Ollama (LLM local)
# Installer Ollama depuis https://ollama.com/download
ollama pull llama3.2:1b   # Modèle rapide (recommandé)
# ou
ollama pull qwen2.5:3b    # Modèle plus performant

## Lancer l'application
python app.py



