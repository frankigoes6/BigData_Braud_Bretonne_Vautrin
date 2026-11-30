# BigData_Braud_Bretonne_Vautrin

Projet **Écosystème Big Data II** — pipeline de traitement des annonces BODACC
(défaillances d'entreprises) en Île-de-France, de 2022 à 2025.

## Auteurs

- BRAUD Frank
- BRETONNE Mathis
- VAUTRIN Denis

## Prérequis

- Python 3.9+
- Un accès au stockage objet **S3 Onyxia** (bucket et identifiants)
- `git`
- Outil de traitement au choix : Spark ou DuckDB (voir `src/`)

## Dataset

| | |
|---|---|
| **Nom** | BODACC — Annonces commerciales (DILA) |
| **Source** | https://www.data.gouv.fr/datasets/bodacc |
| **API** | `https://bodacc-datadila.opendatasoft.com/api/explore/v2.1/catalog/datasets/annonces-commerciales/exports/json` |
| **Licence** | Licence Ouverte / Open Licence Etalab 2.0 |
| **Date de téléchargement** | 2026-11-19 |
| **Taille livrée** | 4,49 Mo — 1 992 annonces (`data/bodacc_idf_2022_2025.json`) |
| **Périmètre** | Île-de-France (75, 77, 78, 91, 92, 93, 94, 95), 2022–2025 |
| **Filtres** | `publicationavis = A`, `familleavis ∈ {collective, vente, conciliation}` |

Le filtre complet représente 171 755 annonces (~360 Mo) ; le fichier livré en est
un échantillon systématique (détail dans `data/README.md`).

## Problématique

Quels départements d'Île-de-France et quels secteurs d'activité concentrent le
plus de procédures collectives entre 2022 et 2025 ? Observe-t-on une saisonnalité
mensuelle des défaillances ? La part de liquidations judiciaires varie-t-elle
selon le secteur ?

## Chemins S3

**Bucket** : `user-f-braud-ece` (bucket personnel Onyxia).

| Donnée | Chemin |
|---|---|
| Brut | `s3://user-f-braud-ece/raw/` — fichier `bodacc_idf_2022_2025.json` |
| Traité | `s3://user-f-braud-ece/processed/bodacc/` |

## Reproduction

```bash
# 1. Cloner le dépôt
git clone git@github.com:frankigoes6/BigData_Braud_Bretonne_Vautrin.git
cd BigData_Braud_Bretonne_Vautrin

# 2. (Re)générer les données brutes — optionnel, le fichier est déjà versionné
python3 src/fetch_bodacc.py

# 3. Déposer le brut sur S3 (adapter l'endpoint à celui de ton compte Onyxia)
export S3_ENDPOINT="https://minio.lab.sspcloud.fr"   # Mon compte > Mes clés S3
aws s3 cp data/bodacc_idf_2022_2025.json \
  "s3://user-f-braud-ece/raw/" --endpoint-url "$S3_ENDPOINT"

# Vérifier
aws s3 ls "s3://user-f-braud-ece/raw/" --endpoint-url "$S3_ENDPOINT"

# 4. Exécuter le pipeline (DuckDB)
python src/quality.py     # métriques brutes   -> data/quality_report.json
python src/build.py       # aplatissement      -> out/clean.parquet
python src/enrich_naf.py  # jointure NAF       -> out/naf.parquet
python src/aggregate.py   # 3 tables           -> out/agg_*.parquet
python src/verify.py      # contrôle : 45 = 45
python src/measure.py     # CSV contre Parquet
python src/upload_s3.py --processed   # dépôt du traité sur S3
```

`enrich_naf.py` interroge l'API SIRENE au premier passage (~1 900 SIREN, 5 requêtes en
parallèle) et met le résultat en cache dans `data/sirene_naf.json`, non versionné. Les
autres étapes réécrivent leurs sorties : le pipeline est idempotent.

## Résultats

Sur 1 992 annonces brutes, 1 991 restent après dédoublonnage, dont 703 ouvertures de
procédure (505 liquidations, 121 redressements, 68 conversions, 9 sauvegardes). Paris
concentre 234 ouvertures, la Seine-Saint-Denis 102 et la Seine-et-Marne 94 ; le
commerce (G) 143 et la construction (F) 129. Rapport et preuves : `docs/rapport.pdf`
et `evidence/`.

## Structure du dépôt

```text
.
├── README.md
├── data/       # données brutes (échantillon BODACC)
├── evidence/   # captures numérotées 01_..., 02_...
├── src/        # code (Python, SQL, ...)
└── k8s/        # manifestes Kubernetes
```
