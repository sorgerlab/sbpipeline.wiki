DataRail is an open source MATLAB toolbox for managing, transforming, visualizing, and modeling data, in particular the high-throughput data encountered in Systems Biology.
 
![](http://sbpipeline.googlecode.com/files/DataRailLogoTitle.png)

## Downloads

The DataRail software, manual and tutorial are available at the [SBPipeline Releases page](https://github.com/sorgerlab/sbpipeline/releases).

## Summary

A novel aspect of DataRail is its focus on data integrity through the use of a flexible metadata structure. As data is processed in the toolbox, DataRail keeps track of data origins and creates an internal copy of functions and parameters that are used. Thus, a DataRail Project is self-contained and can serve as a way to exchange both data and models.

The toolbox comprises the data-handling component of a larger effort in the 
[Cell Decision Processes Center](http://www.cdpcenter.org/) at MIT and Harvard Medical School to create Systems Biology pipeline software (SBPipeline) for managing data, protocols, assumptions, and models.

DataRail was developed by members of the Sorger Lab, Harvard Medical School Department of Systems Biology and of the Lauffenburger Lab, MIT Biological Engineering. The primary developers of DataRail are [Julio Saez-Rodriguez](http://saezrodriguez.googlepages.com/) and Arthur Goldsipe; Jeremy Muhlich and Bjorn Millard also assist in the development of DataRail and are developing additional components of SBPipeline.

Data can be exported in a minimal information standard (MIDAS-Minimal Information for Data Analysis in Systems Biology) as well as in specific formats for other tools such as [CellNetAnalyzer](http://www.mpi-magdeburg.mpg.de/projects/cna/cna.html) and [CellNetOptimizer](http://www.cdpcenter.org/resources/software/cellnetoptimizer/).

## References

You can find more details about DataRail in the following article:

J. Saez-Rodriguez, A. Goldsipe, J. Muhlich, L. Alexopoulos, B. Millard, D. A. Lauffenburger, P. K. Sorger
[Flexible Informatics for Linking Experimental Data to Mathematical Models via DataRail.](http://bioinformatics.oxfordjournals.org/cgi/content/abstract/btn018)
Bioinformatics, 24:6, 840-847 (2008). [doi:10.1093/bioinformatics/btn018](http://dx.doi.org/10.1093/bioinformatics/btn018).
JSR and AG contributed equally to this work.