## Quick Start
```
python nc_coreset.py -p <parameters.yaml> -n <mirnas.tsv> -o <outdir>
```

## Full help text:
```

###########################################
###                                     ###
###   ncOrtho - core set construction   ###
###                                     ###
###########################################

usage: ncCreate [-h] -p <path> -n <path> -o <path> [--threads [int]] [--mgi [int]] [--dust [yes/no]] [--create_model [yes/no]] [--idtype [str]] [--max_anchor_dist [int]] [--verbose [yes/no]]

Build Covariance models of reference miRNAs from core set of orthologs.

Required Arguments:
  -p <path>, --parameters <path>
                        Path to the parameters file in yaml format
  -n <path>, --ncrna <path>
                        Path to tab separated file of reference miRNAs information
  -o <path>, --output <path>
                        Path for the output folder

Optional Arguments:
  --threads [int]       Number of CPU cores to use (Default: All available)
  --mgi [int]           Maximum number of gene insertions in the core species (Default: 3)
  --dust [yes/no]       Use BLASTn dust filter. Will not build models from repeat regions if "yes". (Default: no)
  --create_model [yes/no]
                        set to "no" if you only want to create the alignment. (Default: yes)
  --idtype [str]        Choose the ID in the reference gff file that is compared to the IDs in the pairwise orthologs file (default:GeneID) Options: ID, Name, GeneID, gene_id, CDS
  --max_anchor_dist [int]
                        Number of additional genes to the left and right of the reference miRNA that are to be considered as syntenic anchors. (Default: 3)
  --verbose [yes/no]    Print additional information (Default: no)

```

### max_anchor_dist

Only considering the immediatly neighboring genes of a miRNA can lead to spuriously rejected training sequences due to assembly gaps, missing annotation or insensitive orthology assignments.

If any of these concerns may apply to your core species, you may increase the max_anchor_dist to consider also more distant neighbors as syntenic anchors if no shared syntenic region could be identified with more proximal genes.