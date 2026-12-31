# Décision collective : des agents pour aider au recrutement

[![tests](https://github.com/souhail-elbettachi/projet_sma_recrutement_lecture_cv/actions/workflows/tests.yml/badge.svg)](https://github.com/souhail-elbettachi/projet_sma_recrutement_lecture_cv/actions/workflows/tests.yml)

Cette application compare des candidats à un poste. Quatre agents les évaluent, chacun dans son
domaine, puis négocient et votent. L'application recommande un candidat et explique pourquoi.
**La décision finale revient toujours au recruteur.**

![Page Résultats : le candidat recommandé, les raisons et le classement](docs/images/resultats.png)

## Installation

Il faut Python 3.11 ou plus récent, et Git.

**1. Télécharger le projet**

```
git clone https://github.com/souhail-elbettachi/projet_sma_recrutement_lecture_cv.git
cd projet_sma_recrutement_lecture_cv
```

**2. Installer et lancer**

Sous Windows (PowerShell) :

```powershell
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python -m streamlit run app.py
```

Sous Linux ou macOS :

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m streamlit run app.py
```

**3. Ouvrir <http://localhost:8501>** si le navigateur ne s'ouvre pas tout seul. `Ctrl + C` dans le
terminal arrête l'application.

Les fois suivantes, la dernière commande suffit.

## Utilisation en 4 étapes

Au premier lancement, 8 postes et 60 candidats fictifs sont déjà là : vous pouvez essayer tout de suite.

### 1. Choisir ou créer un poste

Page **Postes** : cliquez sur une ligne pour voir un poste, ou sur **Nouveau poste** pour en créer un.
Les compétences marquées d'une étoile sont obligatoires.

![Page Postes : la liste des postes](docs/images/postes.png)

### 2. Ajouter des candidats

Page **Candidats** : choisissez d'abord le poste, puis une des trois façons d'ajouter un candidat.

| Bouton | Usage |
|---|---|
| **Depuis un CV (PDF)** | le CV remplit le formulaire |
| **Saisie manuelle** | vous remplissez le formulaire |
| **Fichier CSV / Excel** | vous ajoutez plusieurs candidats d'un coup (modèle à télécharger) |

![Page Candidats : les candidats d'un poste et les trois boutons d'ajout](docs/images/candidats.png)

Pour essayer la lecture d'un CV, utilisez `docs/exemples/cv_fictif.pdf`. **Vérifiez les valeurs avant
d'enregistrer** : « D'où vient chaque valeur ? » montre le passage du CV correspondant. Les notes
d'entretien ne viennent jamais du CV : c'est à vous de les remplir.

![Lecture d'un CV : le formulaire rempli et les points à vérifier](docs/images/lecture_cv.png)

### 3. Lancer les agents

Page **Évaluation** : choisissez le poste, puis cliquez sur **Démarrer les agents**. Il faut au moins
deux candidats. La négociation s'affiche en direct.

![Page Évaluation : le déroulement de la négociation](docs/images/evaluation.png)

### 4. Lire le résultat et décider

Page **Résultats** : la recommandation est en haut, les détails sont dans les onglets.

| Onglet | Ce qu'il montre |
|---|---|
| Classement | tous les candidats, avec export CSV et JSON |
| Pourquoi ce résultat ? | les scores, et ce qui pénalise chaque candidat |
| Profil et poste | le candidat comparé aux exigences du poste |
| Négociation | les échanges entre agents, tour par tour |
| Avis des agents | les notes de chaque agent et leurs désaccords |
| Et si ? | le résultat avec d'autres priorités |
| Décision | **votre choix final**, avec un motif si vous ne suivez pas la recommandation |

![Onglet Profil et poste : le candidat comparé au niveau demandé](docs/images/profil.png)

## Comment les agents décident

Le système compte cinq agents, réalisés avec la bibliothèque SPADE :

| Agent | Ce qu'il évalue |
|---|---|
| Technique | les compétences |
| Expérience | les années d'expérience et les projets |
| Formation | les études et les certifications |
| Compétences Comportementales | les notes d'entretien |
| Coordinateur | rien : il organise les échanges et ne vote pas |

1. Chaque agent note les candidats de son côté, sans connaître leur nom.
2. Les agents négocient pendant 3 tours au maximum : ils proposent, critiquent, acceptent ou refusent.
3. Si les quatre évaluateurs acceptent le même candidat, il est recommandé. Sinon, le vote décide.

Un candidat très loin d'une exigence importante peut être **écarté** (par exemple Bac+3 pour un poste à
Bac+5). Son statut l'indique, avec la raison.

Les calculs, le protocole et les mesures sont détaillés dans
**[docs/fonctionnement.md](docs/fonctionnement.md)**.

## Options

**CV scannés.** Un CV scanné est une image : il faut installer
[Tesseract](https://tesseract-ocr.github.io/tessdoc/Installation.html) avec le français, et l'ajouter au
`PATH`. Les PDF ordinaires n'en ont pas besoin.

**Lecture par IA.** L'application lit les CV sans IA et sans rien envoyer sur Internet. On peut activer
Gemini ou un modèle local : voir [Activer Gemini](docs/fonctionnement.md#activer-gemini).

## En cas de problème

| Problème | Solution |
|---|---|
| `streamlit` n'est pas reconnu | utiliser la commande complète : `.venv\Scripts\python -m streamlit run app.py` |
| PowerShell refuse d'exécuter `activate` | inutile de l'activer : les commandes ci-dessus s'en passent |
| « l'OCR Tesseract n'est pas installé » | le CV est scanné : voir [Options](#options) |
| La session échoue, « port 5222 occupé » | fermer l'autre programme qui utilise ce port, puis relancer |
| Repartir de zéro | arrêter l'application et supprimer `recrutement.db` (**efface toutes vos données**) |

## Pour les développeurs

```
python -m pytest
```

Trois tests ont besoin de Tesseract et échouent s'il n'est pas installé. L'organisation du code est
décrite dans [docs/fonctionnement.md](docs/fonctionnement.md#organisation-du-code).

## À savoir

- Projet pédagogique : **utilisez uniquement des données fictives**. Un usage réel relèverait notamment
  de la loi 09-08 sur les données personnelles.
- La lecture d'un CV peut se tromper : la vérification humaine est nécessaire.
- Une seule évaluation tourne à la fois ; les suivantes attendent leur tour.

Voir aussi la [liste complète des limites](docs/fonctionnement.md#limites).

## Auteurs

Souhail El Bettachi et Youssef Benayad, Master Big Data & Intelligence Artificielle,
Université Ibn Tofail. Encadrement : Mme Najat Rafalia.
