# How to Interpret clusterView Plots

clusterView produces a plot showing how the exons in a collection of transcripts match up. The transcripts can come from IsoSeq clusters and/or annotation data. The input to clusterView is either a pickle file of IsoSeq clusters, produced by the matchAnnot script, and/or the annotation file that was used to run matchAnnot.

clusterView came about to provide a way to look at matchAnnot output at the "big picture" level. I.e., to see the relationship between multiple clusters and annotated transcripts in a single view. Existing approaches to doing that fell short:

* The text file output produced by matchAnnot contains lots of good stuff, but the information for a single cluster can take up 100 lines. It isn't easy to correlate that information across multiple clusters.
* Standard genome browsers suffer from a real estate problem: most of the space is taken up by introns. The bits we're  interested in -- the exons -- are tiny in comparison.

Here is an example of clusterView output: 

![](https://raw.githubusercontent.com/TomSkelly/MatchAnnot/master/images/cv_Ldb3.png) 

(The original is in the ../images subdirectory of the matchAnnot distribution, if you'd like to have a closer look with your favorite image viewer. Or just do "View Image" in your browser.)

Here is how to read the plot:

* The plot shows five annotations (in green) and 11 clusters (in blue) for the gene Ldb3 in Mouse. These are stacked vertically, with names along the Y axis. clusterView attempts to group "similar" clusters and annotations vertically.
* The X axis is discontinuous: It only shows regions of sequence which contain exons (either from clusters or annotations). By squeezing out intronic regions, we are able to dedicate our real estate to the interesting (exon-bearing) regions).
* The exon-bearing regions are separated by red vertical lines denoting introns-only regions of the genomic sequence. A red vertical line may represent an intronic region which is quite large (e.g., 100Kb). An exon region may contain more than one exon for a given transcript, if the exons of all the transcripts overlap so that the region is completely covered by exons.
* There are two scales provided for the X axis. The upper scale shows the genomic start coordinates of the regions; the lower scale shows the end coordinates. (Unfortunately, there isn't room for coordinates for every boundary, so they are present only where they fit.) Note that in the above plot the gene of interest is on the reverse strand. The plot shows the mRNA in 5'-to-3' orientation, so the X-axis genomic coordinates are decreasing.
* The small arrows indicate start (in green) and stop (in red) codons in the annotation data.

There is one noteworthy feature of the above plot: The final cluster (c110) includes a long region containing what appear to be retained introns. This takes up a lot of the plot's real estate. This is a very interesting finding, one which needs further investigation. So don't forget about it. But if we also want to look at the other things which are going on in the plot, we can tell clusterView to produce a new plot which omits the big cluster. That will redistribute the real estate so the remaining exons get more of it. Here are the original plot, followed by the plot omitting cluster c110. (I've repeated the original so you can view them side by side.)

Original:
![](https://raw.githubusercontent.com/TomSkelly/MatchAnnot/master/images/cv_Ldb3.png) 
Cluster c110 omitted:
![](https://raw.githubusercontent.com/TomSkelly/MatchAnnot/master/images/cv_Ldb3_plot_omit_c110.png)

A lot has changed here! In the old plot much of the real estate was taken up by the retained introns (if that's what they are) of cluster c110. What used to be a single large region (defined by the extent of the long contiguous retained-intron sequence) has now been broken up into several small regions, and the new picture expands to fill the whole space available.


