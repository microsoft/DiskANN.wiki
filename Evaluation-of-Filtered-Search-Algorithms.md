# Introduction

The DiskANN repository currently contains five different filtered search algorithms, in branches, pull requests, and the main repository. The purpose of this page is to present an experimental evaluation of these five algorithms. This evaluation will be used to decide which filtered algorithms to retain in the main branch. A link to the RFC containing our proposal for which algorithms to retain will be added once it merges to main, but this document will present a standalone evaluation.

# Filtered Search Algorithms

## Inline Filtered Search

Inline filtered search is a simple baseline which I introduced to sanity-check the other filtered search algorithms. It conducts a standard graph search with the only additional step of maintaining a separate queue of every predicate-satisfying element seen so far, and returning the closest $L_{search}$ predicate-satisfying elements at the end of the search. 

The branch implementing inline filtered search is [here](https://github.com/microsoft/DiskANN/blob/users/magdalen/inline-filter/diskann/src/graph/search/inline_filter_search.rs). 

#### Beta Search

Beta search is conceptually very simple. It sets a value $\beta \in (0,1]$, and for a point $p$ encountered during a graph search that satisfies the query filter, the raw distance between the query and $p$ is multiplied by $\beta$. Thus the search is biased towards points which satisfy the filter.

The code for beta search is found [here](https://github.com/microsoft/DiskANN/blob/main/diskann-providers/src/model/graph/provider/layers/betafilter.rs).

## Multi-hop Search

Multi-hop search augments the regular beam search with a step to gather additional candidates satisfying the filter at each visit, and it only inserts nodes satisfying the filter into the queue. During a visit, the nodes satisfying the predicate are added to the queue. The nodes that do not satisfy the predicate are expanded again, and if their neighbors satisfy the predicate, those neighbors have their distance to the query computed and are added to the exploration queue. Multi-hop differs from the other search algorithms in that it computes more label checks than distance comparisons.

The code for multi-hop search is found [here](https://github.com/microsoft/DiskANN/blob/main/diskann/src/graph/search/multihop_search.rs).

## Two-Queue Search (PR #929)

Two-queue search maintains a queue of neighbors satisfying the filter predicate (size k*p), where p is a multiplicative factor set by the user, and a separate, unbounded size queue of the best neighbors found so far, regardless of predicate. The search proceeds as normal with the larger queue, adding any results satisfying the predicate to the filtered queue. The search terminates for one of four reasons: (1) when the closest unexplored node in the regular queue is further away from the query than the furthest node in the filter-satisfying queue, (2) when no candidates remain to visit, (3) the number of hops exceeds a user-set maximum, or (4) the QueryVisitDecision returns a termination. 

The code for two-queue search is found in [this PR](https://github.com/microsoft/DiskANN/pull/929).

## Adaptive L Search (PR #977)

Adaptive L search runs a filtered search in the following way: for each query, it runs a standard search until the search has performed 1000 distance computations. Then, it computes what fraction of the points seen so far satisfy the filter predicate, and scales the L_search parameter up accordingly. See [these lines](https://github.com/microsoft/DiskANN/pull/977/changes#diff-0ed5dd0ab0fa4906e3aa6e0c77d6b381f2a364b4d64df85d81224f609104388eR274-R285) for the exact scaling parameters. It only performs the adaptive scaling at one point during the search, so L_search is capped at 16 times the original value.

The code for adaptive L search was originally contributed in [this PR](https://github.com/microsoft/DiskANN/pull/977). [This branch](https://github.com/microsoft/DiskANN/tree/users/magdalen/inline-with-adaptive-l/) integrates it into benchmark and keeps up-to-date with the main branch.

# Benchmarks

For each dataset, the graph is built once and then all search algorithms are executed on that graph. The best $\beta$ parameter for beta search for each query set was selected from the range of 0.5–0.8. Note that the experiments were run in-memory. The 10@20 recall is reported, but note that since quantization is not used, recall is effectively 10@10 for all algorithms except beta search. Since beta search modifies the distance to predicate-satisfying points and is allowed to return points that do not satisfy the predicate, measuring 10@20 recall may increase the number of correct reports beta search returns.

In this document, *specificity* refers to the percentage of points in the database whose label values satisfy the query point's predicate. Thus, high specificity means many database points satisfy the query predicate, and low specificity means few points satisfy the query predicate. Lower specificity queries typically require more resources to answer correctly.

### Caselaw

The caselaw dataset consists of about 8 million legal cases that were embedded using OpenAI's text-embedding-small model. They have filters consisting of the court type, court name, date range of the case, and court jurisdiction. They are separated into three specificity regimes with 10000 queries in each regime: .005-.01, .01-.1, and .1-.5.

<p align="center"> <img src="https://github.com/user-attachments/assets/4811cf45-949f-427e-b3dd-e8fb77e1ea79" alt="Plot 1" width="49%" /> <img src="https://github.com/user-attachments/assets/f6fb7cc9-e360-401d-8631-ec2984016d83" alt="Plot 2" width="49%" /> </p>

<p align="center"> <img src="https://github.com/user-attachments/assets/73474c99-2ea8-43c8-9c64-af2e33a0fa69" alt="Plot 1" width="49%" /> <img src="https://github.com/user-attachments/assets/9f5f138e-659f-4780-a20a-d6255e1c7e0e" alt="Plot 2" width="49%" /> </p>

<p align="center"> <img src="https://github.com/user-attachments/assets/1a3caafc-abff-4e34-b634-90026ad28e69" alt="Plot 1" width="49%" /> <img src="https://github.com/user-attachments/assets/2e40bb19-c21a-4faf-9767-afdf90c8efbe" alt="Plot 2" width="49%" /> </p>

### YFCC

The YFCC dataset consists of 10 million CLIP embeddings of images with single filters specifying the year the image was taken and the camera type. The query sets have single-filter queries and are separated into three specificity regimes: .0001-.001, .005-.037, and .114-.338. 

<p align="center"> <img src="https://github.com/user-attachments/assets/9a8be7d9-3796-41eb-945c-7c733d73a851" alt="Plot 1" width="49%" /> <img src="https://github.com/user-attachments/assets/dc8dc8f9-eaf9-48a8-88b8-305369344404" alt="Plot 2" width="49%" /> </p>

<p align="center"> <img src="https://github.com/user-attachments/assets/189edb87-c15f-4f42-b90f-0db93b746fb3" alt="Plot 1" width="49%" /> <img src="https://github.com/user-attachments/assets/6d3312f8-58ad-4011-9a03-c896c3111fc0" alt="Plot 2" width="49%" /> </p>

<p align="center"> <img src="https://github.com/user-attachments/assets/4de2bfa7-5a96-4b32-a826-bf5119d69d3c" alt="Plot 1" width="49%" /> <img src="https://github.com/user-attachments/assets/f4b5b9ca-85a0-4dcd-a21a-6be6a6f941b2" alt="Plot 2" width="49%" /> </p>

### Analysis of Benchmark Results

One of the most surprising insights from this data was that inline filtered search, which contains no optimizations other than storing any predicate-satisfying elements, is competitive with all of the filter-specific algorithms except beta search. While achieving slightly less accuracy than other filter-specific algorithms, it is still quite competitive. This suggests that existing filtered algorithms are either not taking advantage of correlations between filters, or that these correlations aren’t present enough to influence the results for these datasets. 

Multi-hop search generally performs fewer distance comparisons than other algorithms, at the cost of more bitmap comparisons. This suggests that it is most successful at using filter information in navigation, and perhaps that further optimizations could compound on this advantage. 

Since adaptive-L search can be thought of as a subroutine of an inline filtered search, we address performance of these two algorithms together. Adaptive-L search is capable of achieving high recall at best or close to best performance for all datasets.

Two-queue search performs similarly to adaptive L search, but at the disadvantage that the main parameter controlling quality of search is a hard cap on the number of hops the search is allowed to perform. 

Beta search never achieves higher maximum recall than other types of search, and in most cases is also strictly slower in overlapping recall ranges. This illustrates that algorithms that adaptively explore more candidates depending on predicate satisfaction perform better.

## Configurations

The specific configurations and parameters for each algorithm can be found in [this branch](https://github.com/microsoft/DiskANN/tree/users/magdalen/filtered_search_configs). Note that these may not remain compatible with later versions of main or the referenced branches.




