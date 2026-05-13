## Query Throughput Comparison of DiskANN3 + In-Memory Providers v0.47 with HNSW and Intel SVS 

All experiments with 32 threads on Azure D32v6 VM using v0.47 with AVX512 enabled.

### With Full-precision vectors

#### Dataset: Wikipedia articles + Cohere embeddings (768 Dimensions, float32)
[wikipedia-1m-float32-32-threads.pdf](https://github.com/user-attachments/files/27574504/wikipedia-1m-float32-32-threads.pdf)
<img width="749" height="447" alt="image" src="https://github.com/user-attachments/assets/e5a845fc-4eca-4e75-b5ec-1cb0207ea5da" />

#### Dataset: MSTuring (100 Dimensions, float32)
[msturing-1m-float32-32-threads.pdf](https://github.com/user-attachments/files/27574509/msturing-1m-float32-32-threads.pdf)
<img width="749" height="446" alt="image" src="https://github.com/user-attachments/assets/8655434f-c340-4554-8072-d1e46cac4ddb" />

### With Spherical Quantized Vectors + Re-ranking

#### Dataset: Wikipedia articles + Cohere embeddings (768 Dimensions, float32)
[wikipedia-1m-quantized-32-threads.pdf](https://github.com/user-attachments/files/27574507/wikipedia-1m-quantized-32-threads.pdf)
<img width="749" height="449" alt="image" src="https://github.com/user-attachments/assets/beca75ec-fba8-4f66-b37a-b84f5ffb9362" />

#### Dataset: MSTuring (100 Dimensions, float32)
[msturing-1m-quantized-32-threads.pdf](https://github.com/user-attachments/files/27574511/msturing-1m-quantized-32-threads.pdf)
<img width="751" height="449" alt="image" src="https://github.com/user-attachments/assets/a7275fef-73f1-40b0-9b36-fdc6b70bfc42" />
