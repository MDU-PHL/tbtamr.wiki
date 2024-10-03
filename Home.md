# tbtAMR
<img src="https://github.com/MDU-PHL/tbtamr/blob/master/tbtamr_logo_transparent.png" width="100" height="70">

**Welcome to the home of `tbtAMR` the newest member of the `tAMR` family of tools - cousin of `abritAMR`**

`tbtAMR` was developed to address the need for a data-driven and flexible solution to inferring DST for _M. tuberculosis_ in a clinical and public health laboratory. 

`tbtAMR` is a very simple idea - users are able to supply at a minimum a vcf file (annotated with snpEff) and either leverage a default mutational catalougue and criteria. Or provide their own catalogues and intepretative criteria in csv format. This means that there is no need for a developer to update logic or databases, which makes updates and therefore reverification much more straightforward and user-firendly in a CPHL setting. In addition, with additional dependencies, if required DST can also be reported from paired-end reads.

![](https://github.com/MDU-PHL/tbtamr/blob/teardown_rebuild/tbtamr_ii.png)
> Created in  BioRender.com

Ultimately the new `tbtAMR` was born out of a need to have lightweight tool that could very easily slip into existing pipelines with few dependencies and very little overhead in terms of maintenance. At its core - it does not matter what sequencing technology is used - as long as there is a vcf file that is annotated correctly (for detailed information about vcf specifications please look [here](http://samtools.github.io/hts-specs/)).

### What is `tbtAMR` not?

`tbtAMR` is not 
* A database or catalogue of mutations (although it can take these as inputs)
* For any sequences that are NOT _M. tuberculosis_
* A tool to identify relationships between sequences or samples

For detailed instructions for installation, basic usage and use of your own custom criteria check out the links on the right
