# How to run clusterView

Run matchAnnot from the command line, as follows:

```
~skellytf/work/MatchAnnot/clusterView.py \
    --gtf /is2/projects/pacbio/scratch/skellytf/data/makeGTF/GENCODE-21/gencode.v21.annotation_with_As_cached_65.pickle \
    --format pickle \
    --matches annotations.pickle \
    --gene KRAS \
    --howmany 100 \
    --yscale 0.7 \
    --details cv_KRAS_details_a549_F02_poly_65.txt \
    --output  cv_KRAS_plot_a549_F02_poly_65.png \
    --title "Top 100 transcripts for KRAS/a549, run 2015-05-19a_836/F02_1 (Ensembl GRCh38) with polyAs at 65%"
```