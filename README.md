# PlantState4D — Genomics

**From genome organization to emergent plant phenotypes**

Edgar S. Correa · Research demonstrator

PlantState4D investigates the molecular, cellular and anatomical basis of emergent plant phenotypes under genotype–environment interactions.

The project integrates bioinformatics, quantitative imaging and experimentally informed biophysical modeling using published experimental datasets.

The modules address complementary scales of observation. They use distinct experimental systems and do not establish a single causal or longitudinal trajectory.

## G01 — Molecular architecture

An experimental cryo-EM reconstruction and its associated atomic model provide the molecular reference for DNA organization around histones. The visualization relates reconstructed electrostatic potential to atomic structure in a nucleosome reconstituted with *Arabidopsis thaliana* histones.

![Experimental reconstruction and atomic representation](assets/G01_molecular_architecture.png)

**Experimental reference:** Osakabe et al. (2024), Nature Communications.

## G02 — Chromosome morphology and spatial architecture

At the chromosome scale, 3D structured illumination microscopy (3D-SIM) provides a spatial reference for DNA-associated fluorescence and sequence-specific signals. The reconstruction of metaphase chromosome 5H of *Hordeum vulgare* combines DAPI and three FISH channels. Independent intensity scales retain the distinction between fluorescence signals; the derived surface is a geometric reference, not a direct measurement of DNA density.

![Chromosome spatial architecture](assets/G02_chromosome_architecture.png)

![Three-dimensional representation of chromosome morphology](assets/G02_chromosome_rotation.gif)

Camera rotation of static experimental data. The selected IMS voxel intensities were preserved exactly in all four VTI channels, and assembly of the main figure was reproduced pixel for pixel. Full raw-to-render replay remains to be verified.

[Reconstruction and display stages](assets/G02_reconstruction_steps.png) · [Randall et al., 2022](https://doi.org/10.1080/19491034.2022.2144013).

## G03 — Experimentally informed multiscale chromatin modeling

The *Arabidopsis* PIN1 locus provides a biologically motivated 355-kb case study linked to auxin transport and plant morphogenesis. Hi-C contacts at 1-kb resolution, reference genomic sequence, candidate nucleosome positions inferred from ATAC-seq, and a DNA centerline derived from the molecular reference inform an exploratory multiscale representation.

![PIN1 chromatin context and idealized DNA](assets/G03_PIN1_multiscale.png)

![PIN1 ATAC-informed camera tour](assets/G03_PIN1_ATAC_tour.gif)

The animation presents static inferred geometry, not molecular dynamics. The double helix is idealized; spatial calibration is provisional.

[Fixed-repeat reference tour](assets/G03_PIN1_fixed_repeat_tour.gif) · [Global view](assets/G03_PIN1_global.png) · [Molecular detail](assets/G03_PIN1_detail.png).

### From organization to regulatory context

![PIN1 accessibility and candidate nucleosome organization](assets/G03_PIN1_regulatory_context.png)

The 180-bp fixed-repeat control and ATAC-informed model represent the same 355,000 genomic positions. Their median center spacings are 180 and 201.5 bp, respectively. The variable model uses 1,621 candidate nucleosomal units; inferred spacings are not direct linker measurements. Accessibility and candidate dyads derive from ATAC-seq and therefore do not provide independent validation of their association.

[Spacing distribution](assets/G03_PIN1_spacing.png) · [Threshold sensitivity](assets/G03_PIN1_linker_sensitivity.png) · [Regional ATAC profiles](assets/G03_ATAC_loci_profiles.png) · [Hi-C fit](assets/G03_PIN1_contact_comparison.png).

The fine-scale optimization converged numerically. The coarse Hi-C fit remains weak (in-sample Spearman rho = 0.144); the stochastic sampler had zero acceptance. The geometries are exploratory, not validated biological conformations.

**Experimental reference:** Teano et al. (2023), Cell Reports.

## Next analytical steps

| Analysis | Question and approach | Intended outcome |
| --- | --- | --- |
| Structural inference | Compare Hi-C fits across replicates, genomic-distance baselines and held-out contacts; test sensitivity to ATAC candidate selection and physical parameters. | Quantify agreement and uncertainty; assess whether additional resolution is justified. |
| ChIP-seq / ChIP-RX | Align H1/H3 and H3K27me3 profiles to common coordinates; compare compatible experimental conditions with appropriate normalization. | Assess local chromatin-associated enrichment and its relationship to inferred organization. |
| RNA-seq | Quantify PIN1 expression and contrast compatible conditions with replicate-aware statistics. | Test for associations between chromatin state and transcriptional output, including null results. |
| Cellular context | Relate genomic hypotheses to auxin-associated imaging and developmental phenotypes. | Formulate testable cross-scale hypotheses without assuming causality. |

The complementary [PlantState4D-Microscopy](https://github.com/EdgarStevenC/PlantState4D-Microscopy) project investigates cellular organization and plant morphogenesis. The analytical framework is intended to be adaptable to other biological systems and experimental designs, subject to organism-specific architecture, measurement resolution and validation requirements.

---

*Research in progress. This demonstrator presents selected results from an evolving investigation; experimental interpretation and methodological refinement are ongoing.*
