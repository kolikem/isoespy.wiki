Welcome to the isoespy wiki!

# Welcome to Isoespy Wiki

**Isoespy** is a Python toolkit for isoform-level visualization and functional analysis based on long-read RNA-seq data.

It enables:
- Structural visualization of transcript isoforms
- Differential expression and isoform usage analysis
- Functional annotation (e.g., domains, signal peptides, subcellular localization)

# Installation

### Requirements
- Python >= 3.9
- CPAT, TransDecoder, edgeR (via R)
- Other dependencies (listed in requirements.txt)

### Install from PyPI
```bash
pip install isoespy

---

### ⚡ Quick Start（クイックスタート）

```markdown
# Quick Start

### Example usage
```bash
isoespy_orfpred --gtf input.gtf --fa genome.fa --out predicted.gtf
isoespy_edger --gtf predicted.gtf --count count.tsv --groupfile group.txt
isoespy_de --gtf predicted.gtf --de edger_output.tsv --out de_annotated.gtf
isoespy_plot --gtf de_annotated.gtf --gene CCL15 --out plot.pdf

---

### 📦 Modules（モジュール別詳細）

#### isoespy_orfpred

```markdown
# isoespy_orfpred

Predicts ORFs for novel transcripts lacking CDS annotations using:
- CPAT for coding potential scoring
- TransDecoder for frame selection

### Input
- GTF (transcript annotation)
- Fasta (genome sequence)

### Output
- GTF with added CDS features

# Input File Format

### GTF
- Transcript structure with exon and possibly CDS annotations

### Count matrix
- Tab-separated: first column = tx_id, remaining columns = sample counts

### Group file
- Two-column tab-separated: sample_name \t group (T or N)

# Output File Format

- Annotated GTF with DE and functional features
- PNG/PDF plots for transcript visualization
- Tables for DE results (from edgeR)

# Use Cases

- Case study: hepatocellular carcinoma isoform visualization
- Plotting transcript usage and protein domain loss

