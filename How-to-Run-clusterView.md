# How to run clusterView

Run clusterView from the command line, as follows:

```
~skellytf/MatchAnnot-master/clusterView.py \
    --gtf /is2/projects/pacbio/scratch/skellytf/data/makeGTF/GENCODE-21/gencode.v21.annotation_with_As_cached_65.pickle \
    --format pickle \
    --matches annotations.pickle \
    --gene KRAS \
    --howmany 100 \
    --omit c12345,c23456 \
    --yscale 0.7 \
    --details cv_KRAS_details_a549_F02_poly_65.txt \
    --output  cv_KRAS_plot_a549_F02_poly_65.png \
    --title "Top 100 transcripts for KRAS/a549, run 2015-05-19a_836/F02_1 (Ensembl GRCh38) with polyAs at 65%"
```
You may not need all those parameters. But clusterView lends itself to fiddling. It is quick to run. So you will probably find yourself running it iteratively, making small tweaks until you like what you see.

The full set of command line parameters is:

```
Usage: clusterView.py [options]

Options:
  --version          show program's version number and exit
  -h, --help         show this help message and exit
  --gtf=GTF          annotations file, in format specified by --format (optional)
  --format=FORMAT    format of annotation file: standard, alt, pickle (def: standard)
  --matches=MATCHES  pickle file from matchAnnot.py (optional)
  --gene=GENE        gene to plot (required)
  --omit=OMIT        clusters to ignore, e.g., c1234,c2345,c3456
  --show=SHOW        clusters to force shown, even if underpopulated
  --howmany=HOWMANY  how many clusters to plot (def: all)
  --nodups           discard exact duplicate clusters (def: keep all)
  --minlen=MINLEN    minimum length of plotted cluster (def: all)
  --maxlen=MAXLEN    maximum length of plotted cluster (def: all)
  --output=OUTPUT    output plot file name (def: exons.png)
  --flip             reverse plot orientation (def: mRNA 5' on left)
  --yscale=YSCALE    amount by which to scale Y axis (def: 1.0)
  --details=DETAILS  output file name for details in text format (def: no output)
  --fasta=FASTA      output directory for fasta files for chosen clusters (def: no output)
  --title=TITLE      title for top of figure
  --notes=NOTES      file of notations to add to plot (experts only!)
```
