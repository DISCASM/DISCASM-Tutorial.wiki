# DISCASM and GMAP-Fusion Tutorial

[DISCASM](https://github.com/DISCASM/DISCASM/wiki) and [GMAP-fusion](https://github.com/GMAP-fusion/GMAP-fusion/wiki) are software focused on exploring transcripts that are ill-represented within a reference genome, either lacking genome representation (missing genes, foreign transcripts) or otherwise not well represented in the reference genome sequence due to chromosomal rearrangements. This is highly relevant for cancer biology for detecting fusion transcripts and oncoviruses from RNA-Seq data. Both tools are briefly described below.

*  [DISCASM](https://github.com/DISCASM/DISCASM/wiki) targets RNA-Seq reads that are discordantly aligned to the genome or lacking alignment to the genome altogether for de novo transcriptome assembly.  De novo transcriptome assembly is performed using either [Trinity](http://trinityrnaseq.github.io) or [Oases](https://www.ebi.ac.uk/~zerbino/oases/).

* [GMAP-fusion](https://github.com/GMAP-fusion/GMAP-fusion/wiki) use the [GMAP](http://research-pub.gene.com/gmap/) aligner to identify candidate fusion transcripts followed by additional analysis to weed out likely artifacts and further score fusion candidates based on RNA-Seq read supporting evidence.

These tools can be used separately or synergistically. In this tutorial, we showcase the latter, where we use DISCASM to first assemble discordant and unmapped reads, and then use GMAP-fusion to identify reconstructed fusion transcripts.  We also further explore the reconstructed transcripts from discordant and genome-unmapped reads to see if we have evidence of foreign transcripts such as derived from cancer-relevant viruses. For exploring foreign transcripts, we leverage [Centrifuge](https://ccb.jhu.edu/software/centrifuge/manual.shtml#centrifuge-example).

## Tutorial Software requirements

To 
