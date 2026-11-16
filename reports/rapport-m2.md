# Rapport comparatif — Kubeflow Pipelines vs Airflow (Lab 2)

**Binôme :** Non renseigné · **Date :** 17/11/2026 · **Machine :** Ubuntu 26.04.1 LTS, 12 vCPU, 15 Go RAM ·
**Dataset :** german-credit (UCI Machine Learning Repository)

## 1. Contexte

Ce laboratoire met en œuvre un pipeline de scoring du risque de crédit composé de six étapes : ingest, validate, prepare, train, evaluate et register. Il utilise le dataset German Credit, qui contient des demandes de crédit à la consommation et dont l'objectif est de détecter les clients présentant un risque de défaut. Les traitements sont exécutés dans des environnements conteneurisés. Kubeflow Pipelines orchestre les composants sur un cluster Kubernetes local créé avec Kind, tandis qu'Apache Airflow orchestre les mêmes étapes à travers un DAG. Les deux orchestrateurs utilisent la même image Docker du projet afin de garantir la cohérence du code exécuté. MLflow assure le suivi des expériences et la gestion du registre des modèles. Le modèle entraîné est enregistré sous le nom scoring-model.

## 2. Résultats quantitatifs

| Mesure | KFP | Airflow |
|---|---|---|
| Installation de zéro (min) | Non mesuré | Non mesuré |
| Temps jusqu'au premier run réussi (min) | Non mesuré | Non mesuré |
| Durée d'un run complet (min) | Non mesurée | Environ 1,05 |
| Relance avec les mêmes paramètres (min) | Non mesurée | Non mesurée |
| Hot-reload : modifier un step et voir le résultat (min) | Non mesuré | Non mesuré |
| Lignes de code propres à l'orchestrateur | Non mesurées | Non mesurées |
| Mémoire consommée par l'outil (Go, docker stats) | Non mesurée | Non mesurée |

Les validations fonctionnelles sont positives pour les deux solutions. KFP a produit au moins deux exécutions réussies, permettant également de vérifier le comportement du cache. Airflow a exécuté avec succès le DAG scoring_dag et ses six tâches. Le run Airflow observé s'est déroulé en environ 63 secondes.

## 3. Analyse qualitative

### Developer experience

KFP permet de définir un pipeline sous forme de composants réutilisables et de dépendances explicites. Son intégration avec Kubernetes facilite l'exécution de traitements conteneurisés. En contrepartie, sa mise en place nécessite plusieurs services et une configuration plus complexe. Airflow propose une approche fondée sur les DAGs Python, plus directe à comprendre pour un développeur Python. Son interface facilite également la consultation des tâches et de leurs états.

### Scaling

KFP bénéficie de l'infrastructure Kubernetes pour distribuer les composants et adapter les ressources de calcul. Airflow peut également distribuer les tâches avec un executor et une infrastructure adaptés, mais le déploiement utilisé dans ce laboratoire ne permet pas de mesurer ses capacités de montée en charge. Aucun benchmark de charge n'a été réalisé.

### Debugging

KFP permet d'inspecter les exécutions et les composants dans son interface. Airflow fournit une visualisation claire des DAGs, des états des tâches et des logs individuels. Dans les deux cas, les logs des conteneurs et le suivi MLflow complètent le diagnostic.

## 4. Recommandation

KFP est préférable lorsque les traitements sont principalement des pipelines ML conteneurisés, que Kubernetes est déjà disponible et que la reproductibilité des composants est importante. Airflow convient davantage à l'orchestration générale de workflows, notamment lorsque plusieurs systèmes et services doivent être coordonnés. Le choix dépend donc de l'environnement existant, des compétences de l'équipe et de la nature des traitements. Pour un projet centré sur le cycle de vie du machine learning sur Kubernetes, KFP constitue ici le choix le plus naturel. Pour des workflows de données hétérogènes, Airflow est une alternative pertinente.

## 5. Limites de la comparaison

Cette comparaison repose sur un seul pipeline, un seul dataset et une infrastructure locale. Elle ne constitue pas un benchmark de performance ou de passage à l'échelle. Les temps d'installation, les temps de développement, la consommation mémoire et les coûts d'exploitation n'ont pas été mesurés dans des conditions identiques. Les résultats observés démontrent le fonctionnement des deux orchestrateurs dans ce laboratoire, mais ne suffisent pas à établir une supériorité générale de l'un sur l'autre. Une comparaison plus complète nécessiterait plusieurs pipelines, des charges différentes et des mesures répétées dans un environnement contrôlé.
