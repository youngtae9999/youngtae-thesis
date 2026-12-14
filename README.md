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

## Project structure

```text
.
├── index.html      # Complete, responsive research website
└── README.md       # Project overview and maintenance instructions
```

The website uses plain HTML, CSS, and JavaScript. The integration experiment data are embedded in `index.html`; the page does not require a web framework, external charting library, or server-side application. The learning curves use round 1 and every fifth round through round 500, with the final accuracy tables reporting the mean over five runs. CAO and CAPO standalone tables are transcribed from the thesis manuscript.

## View or deploy

Open `index.html` in a browser to view the website locally. To publish using GitHub Pages, place `index.html` and `README.md` at the root of the repository, open **Settings → Pages**, choose **Deploy from a branch**, and select the desired branch and root directory. Commit and push the files to publish updates.

## Add original thesis figures

The website includes a self-contained CAO schematic and interactive experimental plots. Original figures from the manuscript can optionally be placed in a `figure/` directory next to `index.html`. Matching figures appear automatically when available; missing figures are not displayed.

Recognized filenames:

- `cao_overview.png`, `cao_resnet56.png`, `cao_resnet56_expansion.png`
- `overview.png`, `symo_explain.png`, `fig2.png`, `fig3.png`
- `fig4.png`, `fig5.png`, `hessian_approximation_structures.png`

## Updating the website

Edit `index.html` to update the title, research text, figures, and resource links. The thesis PDF, presentation, and code links are intentionally left pending until their actual public URLs are available. The final thesis should document the client label-space evaluation protocol for comparisons between the integrated and original CAPO methods.
