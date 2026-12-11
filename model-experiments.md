# Exploratory model experiments

The Power BI report uses the six-, seven- and eight-segment candidates described in the [methodology](methodology.md). The additional experiments below used the same source export and a separate fitting and evaluation protocol. Segment IDs are local to each run.

The project included a numeric k-means baseline and a mixed-data experiment tracked in MLflow. The mixed experiment logged 27 k-prototypes configurations (k from 2 to 10, gamma 0.5, 1 and 2) and nine cuts of a single average-linkage tree fitted on 20,000 customers. K-prototypes was fitted on 5,000 customers and scored on a separate 2,000-customer sample using the same mixed dissimilarity for all settings. Preprocessing used the full export.

| Shortlisted k | Gamma | Reference silhouette | Seed agreement (ARI) | Hierarchical agreement (ARI) | Map |
|---:|---:|---:|---:|---:|---|
| 8 | 1.0 | 0.286 | 0.476 | 0.329 | [UMAP k=8](../evidence/mixed-models/umap_k8.png) |
| 9 | 1.0 | 0.272 | 0.501 | 0.274 | [UMAP k=9](../evidence/mixed-models/umap_k9.png) |
| 6 | 0.5 | 0.263 | 0.669 | 0.221 | [UMAP k=6](../evidence/mixed-models/umap_k6.png) |

The highest silhouette across all tested settings was 0.348 at k=2. Within the assignment shortlist range of six to nine, k=8 had the highest silhouette and strongest agreement with the hierarchical cut, though cross-method agreement was limited. The UMAP plots use a shared two-dimensional layout for visual comparison.

- [K-prototypes cost curves](../evidence/mixed-models/kprototypes_cost.png)
- [Hierarchical merge-height curve](../evidence/mixed-models/hierarchical_cost.png)
- [Segment size and enquiry comparison](../evidence/mixed-models/segment_comparison.png)

The supplied brief also called for Gower distance, bootstrap stability and comparison with a restricted answer key. The experiment shown here used squared numeric distances plus categorical mismatch penalties and compared stability across random starts. These results document that experiment and its hierarchical cross-check.
