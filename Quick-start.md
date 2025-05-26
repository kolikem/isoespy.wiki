---

# Quick Start

### 1. `isoespy-orfpred`

ORF Prediction with `isoespy_orfpred`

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