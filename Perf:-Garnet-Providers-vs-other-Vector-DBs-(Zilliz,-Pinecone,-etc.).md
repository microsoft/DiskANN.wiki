## Comparison between DiskANN3 + Garnet Providers v 1.0.26 and other Vector Databases.

The experiment inserts 1000 vector per sec in the background, and in the foreground measures Query throughput, p99 query latency and recall. 
Measurements were done with [Zilliz's Vector DB Bench](https://github.com/zilliztech/VectorDBBench) on Azure D32v6 VM on the Wikipedia-10M + Cohere Embeddings (768 D, float 32) dataset.  Measurements for other vector DBs are taken from the benchmark website.

DiskANN3 + Garnet outperforms the rest of vector DBs by a large margin:
- Roughly 2x better QPS better than Zilliz (next best) and 5-10x better than the rest. Many Vector DBs cannot even catch up with 1000 vector inserts/second, let alone support 
- Lowest and most stable p99 query latency (<5ms) despite high ingestion rate. Other entries have 10s or 100s of milliseconds latency that fluctuate
- Highest recall.
- Fastest ingestion overall. Ingestion would have been even faster if performed outside Vector DB bench.

The gap increases further at larger scale and higher dimensional embeddings.
<img width="799" height="422" alt="image" src="https://github.com/user-attachments/assets/23fcb647-f5d0-464e-a889-b7c86e9b4611" />
<img width="834" height="447" alt="image" src="https://github.com/user-attachments/assets/e4b0a382-2865-43dc-b3f7-6b1cab1f41b6" />
<img width="742" height="404" alt="image" src="https://github.com/user-attachments/assets/c639c437-8189-4d99-ab6b-844ffae864bb" />
<img width="811" height="421" alt="image" src="https://github.com/user-attachments/assets/85ee8de5-299f-441c-b9eb-e8871d3a2a0c" />


Please see [vectorset](https://github.com/microsoft/DiskANN/blob/main/vectorset/README.md) and [diskann-garnet](https://github.com/microsoft/DiskANN/tree/main/diskann-garnet) crates for code.