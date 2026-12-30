# Rapport — Lab 5 : serving avec KServe

Binôme : Non renseigné · Dataset : `german-credit` · Modèle : `scoring-model` v8 ·
Seuil de décision servi : 0.3182

## 1. Résumé

L'InferenceService `scoring-model` (namespace `scoring`) est déployé en mode **Knative** avec
la passerelle **Kourier** (NodePort 30080, routage par en-tête `Host`) : il sert l'image
personnalisée `localhost:5001/scoring-api` (FastAPI + ONNX Runtime du Lab 4) en protocole V1
`/predict`. L'autoscaling KPA vise 200 requêtes/s par pod (`scaleTarget: 200`) de 0 à 5 pods,
avec scale-to-zero ; le seuil métier servi (`0.3182`, modèle v8) est celui du champion MLflow.
La v2.0.0 (route `/version`, même modèle et même seuil) a d'abord été déployée en canary 90/10,
vérifiée (182 réponses 1.0.0 / 18 réponses 2.0.0 sur 200 requêtes), puis **promue à 100 %**
(révision `scoring-model-predictor-00003`, la révision `00002` restant disponible pour un
rollback).

## 2. Benchmark de latence

Sortie de `uv run python serving/locust_report.py` (requêtes `/predict` seulement) :

| Run | Requêtes | RPS | P50 (ms) | P95 (ms) | P99 (ms) | Erreurs (%) |
|---|---|---|---|---|---|---|
| run_100 | 53730 | 450.9 | 8 | 24 | 66 | 0.00 |
| run_500 | 168498 | 936.6 | 250 | 370 | 430 | 0.00 |
| run_1000 | 172714 | 950.3 | 650 | 840 | 960 | 0.00 |

Point de saturation : le débit plafonne autour de **950 requêtes/s** avec les 5 pods de
`maxReplicas`. Dès 500 utilisateurs, le P99 atteint 430 ms ; à 1 000 utilisateurs le RPS ne
progresse presque plus (936.6 → 950.3, soit +1.5 %) alors que le P99 double (430 → 960 ms) et
que le P50 passe de 250 à 650 ms : la saturation se situe donc entre 500 et 1 000 utilisateurs,
pour un RPS max observé d'environ 950 req/s (0 % d'erreurs sur les trois runs).

## 3. Scale-up observé

| Run | Pods (max observé) | CPU moyen par pod | Temps pour atteindre ce nombre de pods |
|---|---|---|---|
| run_100 | 4 | 268 m (0,27 cœur) | 16 s |
| run_500 | 5 | 477 m (0,48 cœur) | 20 s |
| run_1000 | 5 | 450 m (0,45 cœur) | 0 s (déjà à 5 pods, hérité du run_500) |

Le run 100 démarre à froid (0 pod) et atteint 4 pods en 16 s ; le run 500 complète jusqu'à
`maxReplicas` (5 pods) en 20 s ; le run 1000 trouve déjà 5 pods chauds. La consommation CPU
moyenne par pod (conteneur `kserve-container`, mesurée avec `kubectl top`) reste sous la limite
d'un cœur, ce qui confirme que le goulot est le traitement HTTP/JSON/Python mono-processus
plutôt que l'inférence ONNX elle-même.

Scale-to-zero : délai observé avant 0 pod : ~84 s (fenêtre 60 s + `scale-down-delay` 30 s) ·
démarrage à froid (`curl -w`) : 4,2 s (HTTP 200 en 4,214886 s) · appel à chaud : 0,006 s
(HTTP 200 en 0,005913 s).

## 4. Analyse canary

- Répartition observée sur 200 requêtes : **182 × 1.0.0 / 18 × 2.0.0** (soit 91 % / 9 %).
- Le split est cohérent avec 90/10 : l'attendu est 180/20, l'écart est de +2 pour la v1 et −2
  pour la v2, soit environ 0,5 écart-type pour une loi binomiale Bin(200, 0,10) (σ ≈ 4,2) —
  parfaitement dans la variance statistique normale. Le routage par tags confirme aussi
  `latest-<host>` → `{"version":"2.0.0","model_version":"8"}` et `prev-<host>` →
  `"api_version":"1.0.0"`.
- Décision (promotion ou rollback) et justification : **promotion à 100 %** de la v2.0.0
  (`canaryTrafficPercent: 100`, `LATEST 100`, `READY True`). La v2 expose bien `/version` avec
  `2.0.0`, sert le même modèle v8 et le même seuil 0.3182, et aucune erreur n'a été observée
  pendant le canary ; la révision `00002` (image 1.0.0) reste disponible pour un rollback
  immédiat via `canaryTrafficPercent: 0`.

## 5. Points d'amélioration

- **Capacité** : `maxReplicas: 5` plafonne le débit à ~950 req/s ; augmenter `maxReplicas`
  (8–10) ou abaisser `scaleTarget` (par exemple 150) pour scaler plus tôt et contenir le P99.
- **Efficacité par pod** : le CPU moyen (~450–480 m) reste loin de la limite de 1 cœur ; le
  serveur uvicorn mono-worker est limité par Python. Lancer plusieurs workers uvicorn (ou
  gunicorn) par pod, ou regrouper les requêtes (bonus `BATCH_SIZE=50`), améliorerait le débit
  par pod.
- **Métrique de scaling** : tester `scaleMetric: concurrency` (ou `cpu`) pour comparer avec la
  cible RPS actuelle, et ajuster `window`/`scale-down-delay` selon la volatilité du trafic.
- **Disponibilité** : garder `minReplicas: 1` aux heures ouvrées pour éviter le démarrage à
  froid de ~4,2 s, tout en conservant le scale-to-zero la nuit.
- **Canary** : automatiser la décision de promotion/rollback à partir des métriques (erreurs,
  latence, distribution des scores) — c'est l'objet des Labs 6 et 7.

## 6. (Optionnel) Comparatif des serveurs et bonus batch

Non réalisé dans ce lab (étapes optionnelles Triton/BentoML et bonus batch non exécutés).
