# ImmuneMap: Multimodal Single-Cell Immune Profiling of Human PBMCs using RNA and Protein Data

## Overview

ImmuneMap is an end-to-end multimodal single-cell analysis pipeline developed using Seurat v5 for profiling immune cell populations from human Peripheral Blood Mononuclear Cells (PBMCs).

The project integrates transcriptomic (Gene Expression) and proteomic (Antibody-Derived Tag, ADT) measurements using Weighted Nearest Neighbor (WNN) analysis to improve immune cell identification and biological interpretation.

This workflow demonstrates an industry-relevant approach to multimodal single-cell data analysis commonly used in immunology, translational research, and clinical genomics.

---

## Dataset

### Source

10x Genomics Demonstration Dataset

### Biological Sample

Peripheral Blood Mononuclear Cells (PBMCs) from a healthy human donor obtained from AllCells.

### Experimental Design

Cells were stained using:

**TotalSeq™-C Human Universal Cocktail v2.0 (BioLegend)**

allowing simultaneous measurement of:

* Gene Expression (RNA)
* Cell Surface Proteins (ADT)

After staining, cells were fixed and processed using:

* GEM-X Flex Gene Expression
* Feature Barcode Technology for Protein

The experiment was performed across four hybridization reactions and combined into a single sequencing run.

---

## Sequencing Information

Platform:

Illumina NovaSeq 6000

### Gene Expression Library

* ~68,000 read pairs per cell

### Protein Expression Library

* ~24,000 read pairs per cell

### Sequencing Configuration

* Read 1: 54 cycles
* i7 Index: 10 cycles
* i5 Index: 10 cycles
* Read 2: 60 cycles

### Cell Recovery

Approximately:

* 12,000 total cells detected
* ~3,000 cells per sample

---

## Project Objectives

* Perform multimodal integration of RNA and protein data.
* Identify major immune cell populations.
* Discover cluster-specific marker genes.
* Annotate immune cell types.
* Characterize biological functions using pathway enrichment analysis.
* Build a reproducible single-cell analysis workflow.

---

## Analysis Workflow

```text
Data Loading
    ↓
Quality Control
    ↓
RNA Normalization
    ↓
Variable Feature Selection
    ↓
RNA PCA
    ↓
ADT CLR Normalization
    ↓
ADT PCA
    ↓
Weighted Nearest Neighbor (WNN) Integration
    ↓
UMAP Visualization
    ↓
Clustering
    ↓
Marker Discovery
    ↓
Cell Type Annotation
    ↓
Differential Expression Analysis
    ↓
GO Biological Process Enrichment
```

---

## Methods

### RNA Analysis

* NormalizeData()
* FindVariableFeatures()
* ScaleData()
* RunPCA()

### Protein (ADT) Analysis

* CLR Normalization
* ScaleData()
* RunPCA()

### Multimodal Integration

* FindMultiModalNeighbors()
* RunUMAP()
* FindClusters()

### Cell Annotation

* Marker-based annotation
* SingleR validation

### Functional Analysis

* Differential Expression Analysis
* Gene Ontology Enrichment
* clusterProfiler

---

## Technologies Used

* R
* Seurat v5
* SingleR
* celldex
* clusterProfiler
* ggplot2
* dplyr
* Google Colab

---

## Key Results

The multimodal WNN workflow successfully identified major immune populations including:

* CD4+ T Cells
* CD8+ T Cells
* B Cells
* NK Cells
* Monocytes

Integration of RNA and protein measurements improved immune cell resolution compared to transcriptome-only analysis.

Cluster-specific marker genes and functional enrichment analyses revealed biologically meaningful immune pathways and cellular programs.

---

## Repository Contents

```text
singlecell_rna.ipynb      # Analysis notebook
cluster_markers.csv       # Cluster marker genes
markers.csv               # Differential expression results
cell_types.csv            # Cell type annotations
README.md                 # Project documentation
```

---

## Future Improvements

* Doublet Detection (DoubletFinder)
* Ambient RNA Correction (SoupX)
* Batch Integration (Harmony)
* Cell–Cell Communication Analysis (CellChat)
* Interactive Visualization Dashboard (Shiny)

---

## Author

K Manaswitha Chowdary

M.Sc. Bioinformatics

Project Focus:
Single-Cell Transcriptomics • Immunology • Bioinformatics • Multimodal Data Integration
