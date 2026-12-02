# RNA velocity in developmental pancreas and dentate gyrus

**Python · scVelo · Scanpy · dynamical modeling**

| Standard pancreas velocity | Dynamical pancreas latent time |
| --- | --- |
| ![Standard velocity](figures/scvelo__pancreas_standard_stream.png) | ![Latent time](figures/scvelo__04_latent_time.png) |

[Open the analysis notebook](scvelo_pancreas_dentategyrus_analysis.ipynb) · [Browse all figures](figures/)

RNA velocity estimates transcriptional dynamics from spliced and unspliced RNA; the inferred directions and latent time are model-dependent and should not be interpreted as directly observed lineage tracing.

This project is an exploratory single cell RNA velocity analysis using **scVelo** on two built in developmental datasets: **pancreas** and **dentategyrus**. The goal was not to claim a novel biological discovery, but to understand how RNA velocity, dynamical modeling, latent time, and gene level phase portraits can be used to interpret developmental progression in single cell data.

## Project question
I wanted to understand two things:

1. How much biological structure can already be recovered from the standard scVelo velocity workflow?
2. Does the dynamical model make the trajectory more interpretable than standard velocity alone?

To test that, I used the pancreas dataset as the main analysis and dentategyrus as a second comparison dataset.

## Biological interpretation

### Pancreas
The pancreas dataset gave the clearest result in this project. The velocity stream plot suggested a directional progression beginning in **ductal** and **endocrine progenitor-like regions**, moving through **Ngn3 low**, **Ngn3 high**, and **pre-endocrine** states, and then branching toward differentiated endocrine populations such as **alpha**, **beta**, **delta**, and **epsilon** cells.

This was biologically meaningful because the directionality was not random. The trajectory followed a recognizable developmental structure, and the branching toward distinct endocrine fates made the interpretation more convincing than a simple cluster plot alone.

The **dynamical model** added an important second layer of interpretation. After running `recover_dynamics()` and computing **latent time**, the developmental ordering became easier to explain as a continuous progression rather than only as local arrows on the embedding. In this dataset, latent time strengthened the interpretation by placing progenitor-associated states earlier and more differentiated endocrine states later.

At the gene level, top genes ranked by **fit likelihood** such as **Bicc1, Abcc8, Pcsk2, and Ank** showed structured phase portrait patterns. This suggested that the inferred developmental trajectory was not only visible at the embedding level, but was also supported by gene-specific transcriptional dynamics.

### Dentategyrus
The dentategyrus dataset was used as a second test case to see whether the workflow would still be informative in a different developmental system. The velocity stream plot and latent time plot both suggested ordered progression, showing that the workflow was not limited to pancreas alone.

However, compared with pancreas, the dentategyrus manifold was less immediately intuitive to interpret. The structure was more mixed, and the main trajectory required more caution to identify. This made dentategyrus useful as a comparison dataset because it showed that scVelo can generalize across biological systems, but the clarity of interpretation depends strongly on how well separated and biologically intuitive the underlying cell states are.

## Main comparison
A key part of the notebook is the comparison between:

- **Pancreas, standard velocity**
- **Pancreas, dynamical velocity**
- **Dentategyrus, velocity stream and latent time**

The main conclusion from this comparison is that the **standard pancreas workflow already captured a meaningful developmental direction**, but the **dynamical model provided a stronger temporal interpretation through latent time**. Dentategyrus showed that the workflow can also recover progression in a second dataset, although with lower interpretability than pancreas.

## Main outputs
The notebook generates:
- pancreas velocity stream plot
- pancreas latent time plot
- pancreas phase portrait plots for top fit genes
- dentategyrus velocity stream plot
- dentategyrus latent time plot
- quantitative comparison tables
- qualitative interpretation summary table

## Files
- `scvelo_pancreas_dentategyrus_analysis.ipynb` : cleaned analysis notebook
- `figures/` : saved figures used for reporting and GitHub presentation

## Methods overview
The main workflow includes:
- loading built in scVelo datasets
- checking spliced / unspliced proportions
- PCA and neighbor graph construction with Scanpy
- moment calculation with scVelo
- standard velocity and velocity graph estimation
- dynamical modeling with `recover_dynamics()`
- latent time inference
- gene ranking by `fit_likelihood`
- phase portrait visualization for top genes

## Key takeaway
This project helped me move beyond simply running a tutorial workflow. The pancreas dataset showed how clearly RNA velocity can recover developmental direction when the biological states are well separated, while dentategyrus showed that interpretation becomes harder in more mixed manifolds. The comparison between standard and dynamical velocity also showed that latent time can add a stronger temporal explanation than local arrows alone.

## Requirements
Main Python packages used:
- scvelo
- scanpy
- pandas
- numpy
- matplotlib
