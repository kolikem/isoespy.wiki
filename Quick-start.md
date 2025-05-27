---

# Quick Start

### 1. `isoespy-orfpred`
📄 ORF Prediction with `isoespy_orfpred`

`isoespy_orfpred` is a command for predicting ORFs (Open Reading Frames) of unannotated transcripts (i.e., transcripts without CDS annotations in the GTF file).
It uses both CPAT and TransDecoder to perform a two-step prediction process:
> 1. CPAT is first used to evaluate the coding potential of unannotated transcripts.
> 2. TransDecoder is then applied to those transcripts predicted to have coding potential, in order to identify the most likely ORFs.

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
* If --feature exon and --type nucleotide are specified, the full-length nucleotide sequences of transcripts will be generated.
* If --feature CDS and --type amino_acid are specified, the translated protein sequences will be generated.

Amino Acid Sequence Generation (CDS Mode)
When generating amino acid sequences from CDS features, the script performs the following steps:
1. Extracts nucleotide sequences from the CDS features in the GTF.
2. Translates the sequence in all three reading frames (0, 1, 2).
3. Chooses the leftmost frame without a premature termination codon (PTC).
4. If all frames contain a PTC, the frame with the longest ORF is selected.

In this mode, the output includes:
* A FASTA file with translated amino acid sequences
* A separate text file (.frame) specifying the chosen reading frame for each transcript

```bash
# CLI version
isoespy-makefa --gtf <GTF file> --genome <genome reference> --meta <metadata> \
               --feature <exon/CDS> --type <nucleotide/amino_acid>

# python script version
isoespy_makefa.py --gtf <GTF file> --genome <genome reference> --meta <metadata> \
               --feature <exon/CDS> --type <nucleotide/amino_acid>

```

