# Benchmark de latence — german-credit, modèle v8

1000 appels par backend, après 10 appels de chauffe · x86_64 · Python 3.12.15

| Backend | P50 (ms) | P95 (ms) | P99 (ms) |
|---|---|---|---|
| sklearn_pipeline | 3.326 | 4.300 | 4.857 |
| onnx_python | 0.056 | 0.082 | 0.144 |
| onnx_batch_100 | 0.255 | 0.393 | 0.646 |

Accélération ONNX vs scikit-learn (P50, 1 ligne) : x59.3
