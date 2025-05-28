# Modules

### 1. `isoespy-orfpred`
📄 ORF Prediction with `isoespy_orfpred`

`isoespy_orfpred` is a command for predicting ORFs (Open Reading Frames) of unannotated transcripts (i.e., transcripts without CDS annotations in the GTF file).
It uses both CPAT and TransDecoder to perform a two-step prediction process:
1. CPAT is first used to evaluate the coding potential of unannotated transcripts.
2. TransDecoder is then applied to those transcripts predicted to have coding potential, in order to identify the most likely ORFs.

```bash
# CLI version
isoespy-orfpred --workdir <dir> --hexamer <Path to hexamer table> --model <Path to model> \
                --fasta <nt fasta> --cpatoutprefix <prefix> --transdecoder_path <Path to TransDecoder> \
                --gtf <GTF file> --meta <metadata>

# python script version
isoespy_orfpred.py --workdir <dir> --hexamer <Path to hexamer table> --model <Path to model> \
                --fasta <nt fasta> --cpatoutprefix <prefix> --transdecoder_path <Path to TransDecoder> \
                --gtf <GTF file> --meta <metadata>
```


### 2. `isoespy-makefa`
📄 Sequence Extraction with `isoespy_makefa`

`isoespy_makefa` is a command that extracts nucleotide or amino acid sequences from a GTF file and outputs them in FASTA format.

Inputs
* A GTF file (transcript annotation)
* A reference genome FASTA file
* A metadata file (format is described in a different page)

Features and Usage
The user can specify whether to extract exon or CDS features from the GTF. Based on this selection and the output type (nucleotide or amino_acid), isoespy_makefa will extract and convert the corresponding sequences for each transcript.

Examples:
* If `--feature exon` and `--type nucleotide` are specified, the full-length nucleotide sequences of transcripts will be generated.
* If `--feature CDS` and `--type amino_acid` are specified, the translated protein sequences will be generated.

Amino Acid Sequence Generation (CDS Mode)
When generating amino acid sequences from CDS features, the script performs the following steps:
1. Extracts nucleotide sequences from the CDS features in the GTF.
2. Translates the sequence in all three reading frames (0, 1, 2).
3. Chooses the leftmost frame without a premature termination codon (PTC).
4. If all frames contain a PTC, the frame with the longest ORF is selected.

In this mode, the output includes:
* A FASTA file with translated amino acid sequences
* A separate text file (`.frame`) specifying the chosen reading frame for each transcript

```bash
# CLI version
isoespy-makefa --gtf <GTF file> --genome <genome reference> --meta <metadata> \
               --feature <exon/CDS> --type <nucleotide/amino_acid>

# python script version
isoespy_makefa.py --gtf <GTF file> --genome <genome reference> --meta <metadata> \
               --feature <exon/CDS> --type <nucleotide/amino_acid>

```

### 3. `isoespy-edger`
📄 Differential Expression (DE) with `isoespy_edger`

`isoespy_edger` performs two-group DE analysis using the R package edgeR, and saves the resulting statistics and normalized expression values.

Inputs
* An R script (`--r_script`)
* By default, edgeR_script.R included in isoespy will be used.
* A metadata file
* Specifies the sample groups (e.g., tumor vs. normal) and the FDR threshold.
* A count matrix (TSV format)

Internal Workflow (Default Script)
* The default `edgeR_script.R` performs the following steps:
1. Create a DGEList object from the count data.
2. Apply TMM normalization using the calcNormFactors() function.
3. Construct a design matrix labeling the two groups using model.matrix().
4. Estimate gene-wise dispersion.
5. Perform statistical testing using glmQLF() (quasi-likelihood F-test).

Customization

Users who wish to:
* Use more complex designs (e.g., multi-group, covariate-adjusted)
* Apply alternative statistical tests such as exactTest() or glmLRT()

can provide a custom R script using the `--r_script` argument.

Outputs
* A differential expression result file (including logFC, p-value, FDR, etc.)
* A CPM-normalized expression matrix for downstream use

```bash
# CLI version
isoespy-edger --r_script <R script> --meta_data <metadata> --count_data <expression count> \
              --output_de <DE output> --output_cpm <CPM output>

# python script version
isoespy_edger.py --r_script <R script> --meta_data <metadata> --count_data <expression count> \
              --output_de <DE output> --output_cpm <CPM output>
```


### 4. `isoespy-makegtf`
📄 GTF Annotation Integration with `isoespy_makegtf`

`isoespy_makegtf` merges external annotation TSV into a GTF file for visualization. It is a command for adding annotations to specific transcripts in an existing GTF file. This is done using a supplementary file (_.gtfprep_), which defines transcript-level features to be integrated.

Inputs
* Original GTF file: The base annotation file.
* gtfprep file: A structured file containing additional annotations to be added. (Format described elsewhere in the documentation.)
* Metadata file: Sample or transcript-level information.
* Frame file: Frame information for translated sequences (optional; used when amino acid sequences were generated).

Output
* A new GTF file with the additional annotations integrated into the corresponding transcripts.

```bash
# CLI version
isoespy-makegtf --gtfprep_file <input TSV> --gtf_file <original GTF> --meta_file <metadata> \
                --output <output GTF> --frame_file <frame info file from makefa>

# python script version
isoespy_makegtf.py --gtfprep_file <input TSV> --gtf_file <original GTF> --meta_file <metadata> \
                --output <output GTF> --frame_file <frame info file from makefa>
```

### 5. `isoespy-de`
📄 Isoform-level DE visualization with `isoespy_de`

`isoespy_de` generates illustrations of isoform-level expression patterns and statistical significance between two groups (e.g., tumor vs. normal), based on differential expression (DE) analysis results and transcript annotations.

Input Files
* GTF file: Must contain exon annotations for the gene to be visualized.
* Metadata file: Defines sample groupings or experimental design.
* Expression matrix: A table with isoform-level expression values (e.g., CPM, TPM).
* DE results file (.csv format):
> Column 1: Transcript name

> Column 2: Fold change

> Column 3: FDR (false discovery rate)

Function
* Using these inputs, isoespy_de overlays:
> Isoform structure (from the GTF)

> Expression levels per group

> DE significance (e.g., color coding by FDR or fold change)

This helps users visually interpret how alternative isoforms behave across conditions.

```bash
# CLI version
isoespy-de --gene_name <gene> --gtf_data <GTF> --expression_data <expression> \
           --det_data <DE result> --meta_data <metadata> --compress_introns <int size> \
           --show_outliers <True/False>

# python script version
isoespy_de.py --gene_name <gene> --gtf_data <GTF> --expression_data <expression> \
           --det_data <DE result> --meta_data <metadata> --compress_introns <int size> \
           --show_outliers <True/False>
```

### 6. `isoespy-ff`
📄 Functional Feature Visualization with `isoespy_ff`

`isoespy_ff` enables intuitive interpretation of how isoform structures relate to their functional roles.

This is a visualization command that displays functional annotations of transcript isoforms based on a GTF file. It supports both:
* Positional features:
> Including protein domains, intrinsically disordered regions (IDRs), uORFs, nuclear export signals (NES), and nuclear localization signals (NLS)
> all mapped to genomic coordinates.
* Non-positional qualitative annotations:
> Including expression levels (continuous annotation), subcellular localization (categorical annotation), and NMD status (binary annotation)
> associated with each isoform but not tied to a specific position.

Input Files
* GTF file: Must include annotations for the gene(s) of interest and the relevant features to be visualized.
* Metadata file: Contains groupings, expression values, or qualitative attributes (e.g., localization class, NMD flag) for each transcript.

```bash
# CLI version
isoespy-ff --gene_name <gene> --gtf_data <GTF> --meta_data <metadata> \
           --compress_introns <int size> --annotation <annotation TSV>

# python script version
isoespy_ff.py --gene_name <gene> --gtf_data <GTF> --meta_data <metadata> \
           --compress_introns <int size> --annotation <annotation TSV>
```