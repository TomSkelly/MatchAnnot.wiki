# How to Interpret clusterView Plots

clusterView produces a plot showing how the exons in a collection of transcripts match up. The transcripts can come from IsoSeq clusters or annotation data. The input to clusterView is either a pickle file of IsoSeq clusters, produced by the matchAnnot script, or the annotation file that was used to run matchAnnot.

clusterView came about to provide a way to look at matchAnnot output at the "big picture" level. I.e., to see the relationship between multiple clusters and annotated transcripts in a single view. Existing approaches to doing that fell short:

* The text file output produced by matchAnnot contains lots of good stuff, but the information for a single cluster can take up 100 lines. It isn't easy to correlate that information across multiple clusters.
* Standard genome browsers suffer from a real estate problem: most of the space is taken up by introns. The bits we're  interested in -- the exons -- are tiny in comparison.

Here is an example of clusterView output: ![](https://raw.githubusercontent.com/TomSkelly/MatchAnnot/ec3c41cc6f0b207ad93421876ea36195210c0a63/images/cv_Ldb3.png)

Here is how to read the plot:

* The plot shows five annotations (in green) and 11 clusters (in blue) for the gene Ldb3 in Mouse. These are stacked vertically, with names along the Y axis.
* The X axis is discontinuous: It only shows regions of sequence which contain exons (either from clusters or annotations). By squeezing out intronic regions, we are able to dedicate our real estate to the interesting (exon-bearing) regions).
* The exon-bearing regions are separated by red vertical lines denoting introns-only regions of the genomic sequence. A red vertical line may represent an intronic region which is quite large (e.g., 100Kb).
* There are two scales provided for the X axis. The upper scale shows the genomic start coordinates of the regions; the lower scale shows the end coordinates. Note that in the above plot the gene of interest is on the reverse strand. The plot shows the mRNA in 5'-to-3' orientation, so the X-axis coordinates are decreasing. (Unfortunately, there isn't room for coordinates for every boundary, so they are present only where they fit.)
* The small arrows indicate start (in green) and stop (in red) codons in the annotation data.
