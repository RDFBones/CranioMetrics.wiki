## Extension "FrCranMetr" for RDFBones-O
This is an RDFBones extension for craniometrics. The landmark-based cranial and mandibular measurements of FrCranMetr are according to Burns 2007. However, the extension was named "FrCranMetr" for two reasons. First, the abbreviation should be consistent with all the other extensions developed for RDFBones. Second, table 3.3 of Burns 2007 was used at the department of Biological Anthropology Freiburg to record a subset of craniometric measurements taken from skulls from the Alexander Ecker Collection in order to deal with repatriation claims. For further information on the Alexander Ecker Collection cf. Kästner et al. 2011.

Since the set of measurements is congruent with [FORDISC](https://fac.utk.edu/fordisc-3-1-personal-computer-forensic-discriminant-functions/), the data sets generated in FrCranMetr investigations can be further used for ancestry or sex estimation with [FORDISC](https://fac.utk.edu/fordisc-3-1-personal-computer-forensic-discriminant-functions/).

Furthermore, FrCranMetr is enriched with detailed information on the landmarks used. In the [OBO-version of the FMA](http://www.obofoundry.org/ontology/fma.html), cranial and mandibular landmarks are subclasses of 'Anatomical points of skull'. These classes were integrated in FrCranMetr and the landmark definitions from Burns 2007 were added as descriptions to the relevant classes. Thus, FrCranMetr is more than just a spreadsheet for data entry: FrCranMetr documents the whole investigation process and thereby contributes to transparency and repeatability of anthropological investigations. 

## Anthropological background
FrCranMetr comprises the following 36 measurements (cf. Burns 2007, table 3.3), which are regarded as assays in the framework of RDFBones:

### Cranial measurements:
* GOL (maximum cranial length)
* XCB (maximum cranial breadth)
* ZYB (bizygomatic breadth)
* BBH (maximum cranial height)
* BNL (cranial base length)
* BPL (basion-prosthion length)
* MAB (maxillo-alveolar breadth)
* MAL (maxillo-alveolar length)
* AUB (biauricular breadth)
* UFHT (upper facial height)
* WFB (minimum frontal breadth)
* UFBR (uppper facial breadth)
* NLH (nasal height)
* NLB (nasal breadth)
* OBB (orbital breadth)
* OBH (orbital height)
* EKB (biorbital breadth)
* DKB (interorbital breadth)
* FRC (frontal chord)
* PAC (parietal chord)
* OCC (occipital chord)
* FOL (foramen magnum length)
* FOB (foramen magnum breadth)
* MDH (mastoid length)
* ASB (biasterion breadth)
* ZMB (zygomaxillary breadth)
* MOW (mid-orbital width)

### Mandibular measurements:
* GNI (chin heigth)
* HMF (body height at mental foramen)
* TMF (body thickness at mental foramen)
* CDL (bicondylar breadth)
* GOG (bigonial breadth)
* WRB (minimum ramus breadth)
* XRH (maximum ramus height)
* MLN (mandible length)
* MAN (mandible angle)

The abbreviations for the mandibular measurements are taken from the [FORDISC help file](http://math.mercyhurst.edu/~sousley/Fordisc/Help/Fordisc3_Help.pdf). Interestingly, in the [FORDISC help file](http://math.mercyhurst.edu/~sousley/Fordisc/Help/Fordisc3_Help.pdf), ZMB is just listed as one of Howell's original measurements. However, it was included in FrCranMetr so that table 3.3 from Burns 2007 is fully represented.

## Wiki index
The structure of the FrCranMetr ontology is based on the concept of RDFBones extensions first elaborated in the extension FrSexEst. Thus, this wiki is shorter than the [FrSexEst wiki](https://github.com/RDFBones/FrSexEst/wiki) and focuses more on the anthropological workflow. Readers interested in developing their own extension should rather have a look at the [FrSexEst wiki](https://github.com/RDFBones/FrSexEst/wiki) which discusses some technical as well as philosophical/ontological issues related to extension writing. This wiki covers the following topics:
* [General structure of FrCranMetr](https://github.com/RDFBones/CranioMetrics/wiki/General-structure-of-FrCranMetr)
* [Investigation planning](https://github.com/RDFBones/CranioMetrics/wiki/Investigation-planning)
     - [Study design](https://github.com/RDFBones/CranioMetrics/wiki/Study-design)
* [Study design execution](https://github.com/RDFBones/CranioMetrics/wiki/Study-design-execution)
     - [Specimen collection](https://github.com/RDFBones/CranioMetrics/wiki/Specimen-collection)
     - [Data collection](https://github.com/RDFBones/CranioMetrics/wiki/Data-collection)
* [Conclusion](https://github.com/RDFBones/CranioMetrics/wiki/Conclusion)

The network graphs shown in this wiki follow the [key to symbols in network graphs](https://github.com/RDFBones/RDFBones-O/wiki/Network-graph-legend) defined in the RDFBones-O wiki.

## References
Burns, K. R. (2007). Forensic anthropology training manual. Pearson Education.

FORDISC help file: http://math.mercyhurst.edu/~sousley/Fordisc/Help/Fordisc3_Help.pdf, accessed on the 28th of February 2017

Kästner, M., Ortolf, S., Rüdell, A., Möller, D., & Wittwer-Backofen, U. (2011). The Alexander Ecker Collection in Freiburg. Documenta Archaeobiologiae, 8, 275-284.

