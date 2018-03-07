**Welcome to the PiRATE wiki!**

![](http://www.seanoe.org/data/00406/51795/thumbnail.gif)

PiRATE (a Pipeline to Retrieve and Annotate Transposable Elements) can not be download on Github but on SEANOE (Sea scientific open data publication).  

PiRATE notably integrate: 

I) TE detection

   Approach 1: Similarity-based

     • RepeatMasker [www.repeatmasker.org/](www.repeatmasker.org/) (Smit et al. 1996)
     
     • TE-HMMER 

   Approach 2: Structural-based 

     •	LTRharvest [http://www.zbh.uni-hamburg.de/?id=206](http://www.zbh.uni-hamburg.de/?id=206) (Ellinghaus et al., 2008)
     •
     •
     •
     •
     •
     •
     •

Repetitiveness-based



RepeatMasker (www.repeatmasker.org/), TE-HMMER, LTRharvest (http://www.zbh.uni-hamburg.de/?id=206), MGEScan-nonLTR (http://mgescan.readthedocs.io/en/latest/nonltr.html), Helsearch (http://omictools.com/helsearch-tool), MITE-Hunter (http://target.iplantcollaborative.org/mite_hunter.html), SINEfinder (http://www.plantcell.org/content/23/9/3117), TEdenovo (REPET, https://urgi.versailles.inra.fr/Tools/REPET), RepeatScout (https://bix.ucsd.edu/repeatscout/), 

Each tools used by PiRATE are automated into a stand-alone Galaxy. This PiRATE-Galaxy can be used through a Virtual Machine.

http://doi.org/10.17882/51795

Thus, you only have to download the VM and run it with a Virtual Machine Monitor suh as Virtual Box: https://www.virtualbox.org/

The PiRATE tutorial is available here:

http://archimer.ifremer.fr/doc/00412/52373/

 
***

**Why PiRATE ?**

To date, genome assembly of non-model organisms is usually not at chromosomal level and is higly fragmented. This fragmentation is recognized to be, in part, the result of a bad assembly of the transposable elements (TEs) copies, increasing the difficulty to detect and annotate them.

In this context, we designed a new bioinformatics pipeline named PiRATE for detect, classify and annotate TEs of non-model organisms. We optimized its detection step by gathering every existing TE detection approaches. The goal is to promote the detection of complete TE sequences of every TE families. The detection of complete TE sequences, bearing recognizable conserved domains or specific motifs, allows to facilitate the classification step. The classification step of PiRATE has been improved for algal genomes.

This PiRATE-Galaxy is a suitable and flexible platform to study TEs in the genome of every organisms.
