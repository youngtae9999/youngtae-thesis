# Youngtae Goh — Master's Thesis Website

**Adaptive Federated Learning Methods for Data and Model Heterogeneity**

Youngtae Goh · Pusan National University  
Advisor: Younghwan Yoo

This website presents my master's thesis on adaptive federated learning under data and model heterogeneity. It introduces two complementary methods and their integration for collaborative learning across clients with heterogeneous data distributions and computational resources.

## Research overview

- **CAO — Class Aware One-vs-Rest:** A personalized federated learning method that selectively trains and aggregates independent classification heads to mitigate local drift and support class scalability.
- **CAPO — Curvature Aware Pruning and Optimization:** A heterogeneous federated learning method that uses server-side curvature estimation, synthetic Gaussian inputs, and weight space symmetries for resource-adaptive submodel extraction and second-order local optimization.
- **CAO+CAPO:** An integrated approach that combines class-aware training and aggregation with curvature-aware model extraction and optimization.

## Website contents

- Thesis abstract, research background, and objectives
- Method descriptions, conceptual diagrams, and experimental configurations
- CAO performance, class expansion, pretrained models, and additional backbone experiments
- CAPO accuracy comparisons, curvature approximation, and communication analysis
- Interactive CAO+CAPO learning curves and final accuracy tables for CIFAR-10 and CIFAR-100 at Dirichlet parameters of 0.3 and 0.1
- Conclusions, future research directions, and selected references
- Thesis, presentation, and source code resource section (links will be added when available)
