# Rapport — Lab 4 : packaging du modèle

Binôme : Non renseigné · Dataset : `german-credit` · Modèle : `scoring-model` v8 (`champion`, run `90aaab8ac4d6427e9ac8e89cb3278544`)

## 1. Comparatif des tailles

| Image | Taille | CVE HIGH + CRITICAL |
|---|---|---|
| `scoring-api:naive` | 2,19 Go | 459 (453 HIGH, 6 CRITICAL) |
| `scoring-api:optimized` | 429 Mo | 53 (53 HIGH, 0 CRITICAL) |
| `scoring-api:bentoml` | 1,41 Go | 214 (211 HIGH, 3 CRITICAL) |

Tailles mesurées avec `docker images scoring-api`. Les rapports Trivy correspondants sont dans
`reports/trivy_naive.txt`, `reports/trivy_optimized.txt` et `reports/trivy_bentoml.txt`.

## 2. Comparatif des latences

Benchmark exécuté sur `x86_64` avec Python 3.12.15 : 1 000 appels par backend, après 10 appels
de chauffe (`reports/benchmark.md`).

| Backend | P50 (ms) | P95 (ms) | P99 (ms) |
|---|---|---|---|
| sklearn_pipeline | 3.326 | 4.300 | 4.857 |
| onnx_python | 0.056 | 0.082 | 0.144 |
| onnx_batch_100 | 0.255 | 0.393 | 0.646 |

Accélération ONNX Runtime vs pipeline scikit-learn sur une ligne (P50) : **×59,3**.

## 3. Interprétation

- **Pourquoi l'image optimisée est-elle plus petite ?** Elle part de `python:3.12-slim` au lieu
  de l'image `python:3.12` complète, et utilise un build multi-stage : le stage `builder` installe
  uniquement les dépendances dans `/deps`, puis le stage `runtime` ne copie que ce dossier, le
  code utile et le modèle ONNX. Le `.dockerignore` en liste blanche évite d'envoyer au démon
  `.venv/`, `.git/`, `data/` et `.env` (aucun secret dans le contexte de build). Les dépendances
  de serving sont épinglées et excluent MLflow, scikit-learn et skl2onnx ; les tests et caches
  Python des paquets sont aussi retirés du stage builder. Résultat : 429 Mo contre 2,19 Go pour la
  baseline naïve, soit environ 5× moins, avec en plus un utilisateur non-root `ml` (UID 10001) et
  un `HEALTHCHECK`. La baseline naïve copie tout le dépôt (dont `.env` et `.git`) et tourne en
  root : elle ne doit jamais être poussée.
- **Pourquoi ONNX est-il plus rapide que scikit-learn ?** Le graphe ONNX contient déjà tout le
  prétraitement (imputation, standardisation, one-hot) et son exécution est compilée par ONNX
  Runtime. Pour une ligne, scikit-learn passe surtout son temps dans les surcoûts Python et
  pandas : validation du DataFrame, sélection des colonnes par nom et appels successifs aux
  transformateurs. ONNX Runtime exécute directement le graphe en 0,056 ms (P50), soit environ
  59× plus vite que le pipeline scikit-learn (3,326 ms). Le lot de 100 lignes coûte 0,255 ms,
  ce qui montre que le coût fixe domine pour une requête unitaire.
- **Que montrent les scans Trivy et ModelScan ?** Trivy montre que la réduction de la surface
  d'attaque est réelle : 53 vulnérabilités HIGH/CRITICAL et 0 CRITICAL pour l'image optimisée,
  contre 459 (dont 6 CRITICAL) pour la naïve et 214 (dont 3 CRITICAL) pour BentoML. Les CVE
  restantes de l'image optimisée viennent de la base Debian slim et devront être surveillées par
  des reconstructions régulières. ModelScan ne détecte aucun problème sur `model.onnx` — mais il
  l'ignore (`skipped`) car il ne lit pas le format ONNX, qui est sûr par construction (graphe
  protobuf déclaratif sans code exécutable). En revanche, sur les pickles de démonstration, il
  trouve bien 1 problème CRITICAL dans `malicious.pkl` (`Use of unsafe operator 'system' from
  module 'posix'`), tandis que `model.pkl` passe sans alerte : le danger vient du chargement du
  pickle, pas du modèle. Le modèle MLflow 3 est stocké en `.skops` (ignoré par ModelScan) et
  `get_untrusted_types()` ne liste que `['numpy.dtype']`, un type inoffensif explicitement
  autorisé. En production, on préfère donc ONNX, qui n'exécute aucun code au chargement.

## 4. Choix recommandé

On retient **`localhost:5001/scoring-api:1.0.0`**, c'est-à-dire l'image FastAPI + ONNX optimisée
(`scoring-api:optimized`), pour la production de ce cas d'usage. C'est la plus petite (429 Mo,
sous la limite de 500 Mo), la plus rapide (×59 sur l'inférence unitaire), la seule sans CVE
CRITICAL dans le scan Trivy, non-root, munie d'un healthcheck et liée par labels à la version 8
du modèle MLflow. Le modèle est figé dans l'image : le conteneur démarre sans réseau ni MLflow,
et ce qui est scanné est exactement ce qui tourne. BentoML reste utile comme variante de
prototypage ou de comparaison, mais son image est plus lourde (1,41 Go), plus vulnérable et
repose sur un pickle joblib ; son endpoint renvoie aussi 400 au lieu de 422 sur requête invalide.
La baseline naïve est à écarter (taille, secrets embarqués, root, 6 CVE CRITICAL).

## 5. Pistes d'amélioration

- Quantization INT8 du graphe ONNX et éventuelle optimisation du modèle pour réduire encore la
  latence et la taille, même si le modèle actuel est déjà très léger (11,1 ko).
- Image `distroless` ou base minimale (par exemple Python distroless/Chainguard) et épinglage de
  la base par digest pour réduire les CVE Debian et garantir la reproductibilité.
- Reconstructions et scans Trivy/ModelScan automatisés en CI (échec sur CRITICAL), génération de
  SBOM et signature de l'image (cosign) avant push.
- Alléger encore les dépendances runtime : `serve.py` n'utilise que NumPy et ONNX Runtime ; si
  `dataset_config.py` est découplé de pandas, retirer pandas de l'image de serving économiserait
  plusieurs dizaines de Mo.
- Préchargement/mise en cache du modèle dans un volume ou un Init Container si le modèle doit
  être mis à jour sans reconstruire l'image, et passage à plusieurs workers Uvicorn ou à
  l'autoscaling KServe pour absorber la charge (le test Locust a tenu ~820 req/s sans échec sur
  un seul worker, avec une latence qui vient surtout de la file d'attente).
- Pour BentoML : validation personnalisée pour revenir à 422, export ONNX du modèle Bento et
  nettoyage des dépendances afin de rapprocher son image de l'image optimisée.
