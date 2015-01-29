**Welcome to the MatchAnnot wiki!**

MatchAnnot is a collection of Python scripts which can be used to analyze the output of the PacBio IsoSeq pipeline. The scripts are intended to be run from the Linux command line. 

Installing MatchAnnot is simple. See: [[How To Install MatchAnnot]].

The main scripts include:

* **matchAnnot.py**: Read a SAM file showing alignments of IsoSeq clusters to a genomic reference, and a GTF file of annotations. The SAM file should be created using a splice-aware aligner such as STAR or GMAP. For each aligned cluster, the script finds any genes in the annotations that overlap the cluster coordinates. For each such gene (usually there's only one), the script examines each annotated transcript, exon by exon, to find the one that best matches the IsoSeq cluster. The results are written to a text file, in increasing levels of detail for each transcript, depending on the goodness of the match.

    For more on matchAnnot, see:

    * [[How to Run matchAnnot]]
    * [[How to Interpret matchAnnot Output]]

* **clusterView.py**: Read the output of matchAnnot.py and the annotations GTF file used to produce it. Produce a plot showing the exon-by-exon alignment of the annotations and the IsoSeq clusters. The plot includes only genomic regions containing exons (from either annotations or clusters). This addresses the scale problem encountered when using a standard genome browser to examine transcripts emanating from genes with large intronic regions.

    For more on clusterView, see:

    * [[How to Run clusterView]]
    * [[How to Interpret clusterView Plots]]