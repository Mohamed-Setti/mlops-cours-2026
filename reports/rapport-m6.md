# Rapport — Lab 6 : CI/CD/CT de bout en bout

Binôme : Non renseigné · Fork : `Mohamed-Setti/mlops-cours-2026` · Dataset : `german-credit` · Image en prod à la fin du lab : `localhost:5001/scoring-api:2.1.19` · `@champion` : v10

## 1. Architecture

```
 Développeur / bot CT                GitHub Actions (ou CI locale)            GHCR (ou localhost:5001)
 (gitops.py, trigger_ct.py)          test -> build -> smoke -> push         image scoring-api:TAG
          |                                   |                                      ^
          | git push (pousse)                 | docker build/push (pousse)          |
          v                                   v                                      |
   +-----------------------+   push main   +------------------------------+           |
   | Git : main            |<--------------| job deploy-staging           |           |
   | k8s/overlays/*        |               | commit gitops(staging): ...  |           |
   | packaging/model/      |               +------------------------------+           |
   +-----------------------+                                                          |
        ^            ^                                                                 |
        | poll/tire  | tire (sync auto, prune, selfHeal, réconciliation périodique)     |
        |            +-----------------------------+                                   |
        |                                          |                                   |
   Evidently (detect)                       Argo CD (scoring-staging, scoring-prod)    |
        | pousse rapport + lot vers MLflow          | applique Kustomize              |
        | POST /drift (Bearer token)               v                                  |
        v                                   KServe staging / prod (ISVC) ------------+
   Webhook CT (trigger_ct serve) ---------> KFP ct-pipeline (tire le lot et le modèle
        |  POST KFP API (pousse)                  dans MLflow ; pousse runs et @champion)
        |  suit le run, puis gitops.release       |
        |                                          v
        +--------------------------------> MLflow (scoring, scoring-drift, Registry)
                                              artefacts S3/SeaweedFS
```

Flux et responsabilités :

| Flux | Qui pousse | Qui tire |
|---|---|---|
| Code et modèles (`main`) | développeur, bot CT (`gitops.release`, commit `ct: scoring-model vN`) | CI (checkout), Argo CD (polling du dépôt) |
| Image `scoring-api` | CI (`build`/`push` GHCR, ou `gitops local-ci` vers `localhost:5001` hors ligne) | KServe (kubelet, pull de l'image au déploiement) |
| Overlays staging/prod | CI (`gitops deploy --env staging`), outil GitOps / bot CT (`gitops deploy --env prod --canary 10`, `promote`) | Argo CD, qui applique les manifests dans les namespaces |
| Rapport de dérive et lot récent | `trigger_ct detect` (Evidently) vers MLflow (`scoring-drift`) | KFP `ingest-ct-data` (artefact `data_uri`) |
| Événement de dérive | Evidently (`trigger_ct detect` / `send`) en HTTP POST | webhook CT (`POST /drift`, authentifié par jeton) |
| Run CT et modèle | KFP (`train`, `register_challenger`, `promotion_gate`) vers MLflow et le Registry (`@challenger`, `@champion`) | webhook CT (`wait_for_run_completion`, `gitops.release`) |
| Trafic | Kourier route par en-tête `Host` (`latest-`, `prev-` ou répartition canary) | KServe, qui sert les révisions `scoring-model-predictor-*` |

Les composants restent découplés : le pipeline KFP ne touche jamais au cluster ; il ne fait
que produire un `@champion` dans MLflow. La mise en production est toujours un commit Git
appliqué par Argo CD, comme pour un humain. Dans cet environnement hors ligne (pas de CLI
`gh`, pas de runners GitHub Actions), le dépôt distant lu par Argo CD est le git-server du
cluster (`git://git-server.gitops-e2e...`, remote `local`) et la CI est remplacée par
`pipelines.gitops local-ci` / `CT_LOCAL_CI=1` (même build Docker, même push, même commit de
staging), avec le registry local `localhost:5001`.

## 2. Temps du cycle

Démo de l'étape 9 exécutée le 2026-12-31 (horodatages UTC ; `git log` est en `+01:00`) :
dérive Evidently sur 15 % des variables (`duration`, `credit_amount`, `age` × 1,5), run KFP
`492b1371-645b-49f1-9c80-f7b0641395db`, modèle v10, image `2.1.19`. Sources : journal du
webhook (`trigger_ct serve`), `git log --format='%ci %s'`, API KFP, historique des
Applications Argo CD et conditions de l'InferenceService.

| Étape | Début | Fin | Durée |
|---|---|---|---|
| Dérive détectée → run KFP lancé | 03:44:35 (rapport Evidently, lot `runs:/ee56394f…`) | 03:44:36 (création du run KFP) | ~1 s (POST webhook accepté à 03:44:37 ; `detect` de 03:44:31 à 03:44:37) |
| Pipeline CT (ingest → gate) | 03:44:36 | 03:48:18 | 3 min 42 s (222 s) |
| Commit du modèle → image publiée (CI) | 03:48:26 (`7757a5a ct: scoring-model v10 …`) | 03:48:30 (`d0c6dc7 gitops(staging): …:2.1.19`) | 4 s (CI locale : build/push Docker local + commit staging) |
| Image publiée → staging servi | 03:48:30 (commit staging) | 03:51:41 (ISVC staging `Ready`, révision `00003`) | 3 min 11 s (Argo CD déploie à 03:51:25, puis 16 s de démarrage à froid) |
| Canary 10 % → promotion 100 % | 03:51:45 (commit canary `10b33c2`) | 03:53:47 (commit promote `0339c68` ; 100 % servi à 03:55:21) | 2 min 02 s jusqu'à la décision (canary prêt à 03:53:41, 50 prédictions, commit) ; 3 min 36 s jusqu'à 100 % effectif (sync Argo CD 03:55:20, `Ready` 03:55:21) |
| **Cycle complet** | 03:44:35 (dérive détectée) | 03:55:21 (prod 100 % prête) | **10 min 46 s** (646 s) ; 9 min 12 s jusqu'au commit de promotion |

Détail du pipeline CT (pods exécuteurs) : `ingest-ct-data` (03:44:57 → 03:45:07),
`validate-data` (03:45:27 → 03:45:37), `prepare-features` (03:45:57 → 03:46:04),
`train-model` (03:46:27 → 03:46:38), `evaluate-model` (03:46:57 → 03:47:06),
`register-challenger` (03:47:27 → 03:47:35), `promotion-gate` (03:47:58 → 03:48:05) ;
run KFP terminé à 03:48:18, avec environ 20 s de latence d'orchestration KFP entre
chaque tâche.

Quelle étape domine, et comment la raccourcir ? Le pipeline CT (3 min 42 s) et surtout les
délais de synchronisation Argo CD + démarrages à froid (staging 3 min 11 s dont 2 min 55 s
avant le déploiement Argo CD ; canary puis promotion ~1 min 40 s de sync à chaque palier)
dominent. Pour raccourcir : webhook/refresh Argo CD pour une synchro quasi immédiate (ou
réconciliation plus courte qu'ici), garder `minReplicas: 1` en staging pour supprimer le
cold start, réduire le polling KFP, et en CI réelle mutualiser le cache Docker/GitHub
Actions (le build local n'a pris que 4 s grâce au cache, mais Actions ajoute checkout,
tests et push réseau).

> Remarque : un premier essai avec `simulate --factor 2` a été arrêté par la gate de
> validation GX (`validate-data` : 2/67 attentes en échec, `duration` et `age` hors bornes
> du contrat) — run KFP `d4d225df…` en échec avant l'entraînement. La démo a donc été
> relancée avec le facteur par défaut 1,5 (dérive 15 %), conforme au contrat de données.

## 3. Gates et décisions

- **Gate de promotion (KFP, `promotion-gate`, version 10)** : sur les données récentes du lot
  (`test_data` du pipeline), avec `max_cost_increase=0` et `metrics.promotion_threshold=0.70` :

  | Modèle | `roc_auc` | coût métier |
  |---|---|---|
  | challenger v10 | 0.8094 | 108 |
  | champion v9 | 0.8094 | 108 |

  Règles : `roc_auc >= 0.7` → **OK** ; `business_cost <= 108` (coût du champion v9) →
  **OK**. Décision : **PROMUE** (`promotion=passed`, `validation_status=passed`,
  `previous_champion=9`, `ct_trigger=evidently-drift`, `kfp_run_id=492b1371…`) ;
  `@champion` passe de v9 à v10. (Lors du premier cycle CT, v9 avait aussi été promu
  contre v8 : 0.8094/108 contre 0.8050/124.)
- **Canary** : 10 % du trafic (`gitops deploy --env prod --canary 10 --push`, commit
  `10b33c2`), Argo CD applique à 03:53:27, révision `scoring-model-predictor-00006` prête à
  03:53:41 (révision précédente `00005` conservée pour le retour arrière). Analyse naïve du
  webhook : 50 prédictions `/predict` sur la route `latest-`, réponses 200 et probabilités
  dans `[0, 1]`, aucune erreur → **promotion à 100 %** (commit `0339c68`, servi à 03:55:21,
  `latest-` renvoie `{"version":"2.1.19","model_version":"10"}`, soit le `@champion` v10).
  Le rollback (`gitops rollback --push`) aurait mis le canary à 0 % et restauré
  `@champion` v9, avec le tag `promotion=rolled_back` ; il n'a pas été nécessaire.

## 4. Points d'attention

- **Sécurité du webhook** : `POST /drift` exige `Authorization: Bearer <CT_WEBHOOK_TOKEN>`,
  comparé avec `secrets.compare_digest` ; sans jeton ou avec un mauvais jeton, réponse 401
  (vérifié pendant la démo). Le jeton est généré dans `.env` (ignoré par Git) et le contrôle
  `check.sh` vérifie qu'il n'apparaît dans aucun commit de `main`. En production il faudrait
  un secret managé (Vault/SOPS/Secrets Manager), une rotation, et un endpoint TLS derrière un
  reverse proxy ou le cluster, pas un serveur Uvicorn lié à `127.0.0.1` sur un poste.
- **Gate humaine ou automatique sur le CT** : la gate KFP est automatique et vérifie deux
  règles sur les mêmes données récentes que le champion : `roc_auc >= 0.7` et coût métier
  du challenger <= coût du champion (tolérance `max_cost_increase=0`). Le refus n'est pas une
  erreur du pipeline : le champion reste en place. La gate de validation des données (GX) a
  d'ailleurs bloqué le lot trop dérivé (`factor 2`) avant l'entraînement. Pour un modèle
  sensible, on peut exiger une revue humaine de la PR ouverte par le bot avant fusion sur
  `main` ; ici le bot pousse directement sur `main`, ce qui est acceptable pour l'exercice
  mais à encadrer en prod.
- **Retour arrière** : `gitops rollback` remet `canaryTrafficPercent` à 0 (la révision
  précédente reste chaude) et restaure `@champion` vers `previous_champion` si le canary
  retiré servait bien le champion courant, avec le tag `promotion=rolled_back`. Le rollback
  est donc un commit Git, traçable et réversible, pas une modification manuelle du cluster
  (qu'Argo CD `selfHeal` écraserait).
- **Secrets** : `.env` contient `CT_WEBHOOK_TOKEN` et les accès locaux ; il est ignoré par
  Git. Les identifiants S3/MLflow/KFP internes restent dans les Secrets Kubernetes des
  namespaces `mlflow` et `kubeflow`. Aucun secret n'est écrit dans les overlays ni dans les
  commits. En prod, utiliser des secrets managés et des identités de workload dédiées,
  avec un jeton de bot limité au dépôt et au seul chemin autorisé.
- **Données et dérive** : le lot récent est simulé (`simulate`) puis étiqueté ; en prod il
  faudrait des données réellement récentes, disponibles avec un délai d'étiquetage maîtrisé,
  et surveiller aussi la dérive des prédictions et la qualité des données.

## 5. Différences avec la prod

- **Dépôt et CI** : GitHub + Actions + GHCR avec branches protégées et PR. Ici, faute de
  `gh`/runners, le dépôt lu par Argo CD est un git-server dans le cluster et la CI est le
  mode `local-ci` (build/push `localhost:5001`, commit staging équivalent). En prod, il
  faudrait retrouver le workflow `.github/workflows/ci.yml` (3 jobs : test, build,
  deploy-staging), des images GHCR immuables et un environnement de runners isolé.
- **Bot dans le cluster** : le webhook et le suivi des runs tournent sur le poste, avec
  KFP/MLflow exposés par port-forward. En prod : Deployment du webhook dans le cluster,
  Service/Ingress TLS, authentification par secret managé, GitHub App ou jeton finement
  scopé, et stockage persistant de l'état/cooldown (ici en mémoire, perdu au redémarrage).
- **Gouvernance** : bot qui pousse directement sur `main` ici ; en prod, PR automatique avec
  rapport de la gate en description, approbation humaine, audit signé et séparation des
  rôles (le bot ne doit pas pouvoir modifier les workflows ni les secrets).
- **Environnements et données** : MLflow et S3 locaux (SeaweedFS) mono-cluster, overlays
  staging/prod dans le même cluster kind. En prod : environnements séparés, secrets
  managés, sauvegardes/DR, supervision des coûts, réseau et politiques d'accès, métriques
  métier et données réelles étiquetées.
- **Décision canary** : l'analyse actuelle est naïve (50 requêtes `/predict` sur la route
  `latest-`, aucune erreur tolérée) ; le Lab 7 la remplacera par une comparaison Prometheus
  des métriques (erreurs, latence, distribution des scores), avec paliers 10 → 50 → 100.

## 6. Captures d'écran

Environnement hors ligne sans navigateur ni onglet Actions : les sorties ci-dessous sont les
équivalents texte des captures demandées.

**Argo CD — Applications Synced/Healthy :**

```
NAME              SYNC STATUS   HEALTH STATUS   REVISION
scoring-prod      Synced        Healthy         0339c68
scoring-staging   Synced        Healthy         0339c68

NAME                                  READY   STATUS    RESTARTS   AGE
argocd-application-controller-0       1/1     Running   0          ...
argocd-redis-...                      1/1     Running   0          ...
argocd-repo-server-...                1/1     Running   0          ...
argocd-server-...                     1/1     Running   0          ...
```

**Run CT réussi dans KFP et rapport de la gate :**

```
Run 492b1371-645b-49f1-9c80-f7b0641395db : SUCCEEDED, nouveau @champion : 10

## Gate de promotion : version 10 PROMUE

| Règle | Résultat |
|---|---|
| roc_auc >= 0.7 | OK |
| business_cost <= 108 (champion v9) | OK |

| Modèle | roc_auc | coût métier |
|---|---|---|
| challenger v10 | 0.8094 | 108 |
| champion v9 | 0.8094 | 108 |
```

**CI — équivalent local du run vert (pas de `gh`/Actions ici) :**

```
[7757a5a] ct: scoring-model v10 (run KFP 492b1371, drift_share=0.15) -> local/main (Argo CD l'appliquera)
[d0c6dc7] gitops(staging): localhost:5001/scoring-api:2.1.19 [7757a5a] -> local/main (Argo CD l'appliquera)
Image 2.1.19 (modèle v10) en staging
```

**Canary / production (`kubectl get isvc -n scoring`) :**

```
# pendant le canary 10 % (Argo CD deployedAt 03:53:27, révision prête 03:53:41)
scoring-model   READY=True   PREV=90   LATEST=10   latestReady=scoring-model-predictor-00006

# après promotion 100 % (03:55:21)
scoring-model   READY=True   LATEST=100   latestReady=scoring-model-predictor-00006
latest-scoring-model-predictor.scoring.example.com/version
  -> {"version":"2.1.19","model_version":"10"}
```
