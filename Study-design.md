The study design is a bundle of information that is used to define a specific type of investigation. It provides answers to the following questions. What material is suitable for this type of investigation? Which assays are carried out? What kinds of data are collected? Therefore, a detailed study design lies at the heart of every extension.

[[/Graphs_FrCranMetr/StudyDesign2.jpg]]

### Protocol
According to the OBI ontology, a protocol is defined as follows:
>“A plan specification which has sufficient level of detail and quantitative information to communicate it between investigation agents, so that different investigation agents will reliably be able to independently reproduce the process.”

In case of FrCranMetr, table 3.3 from Burns 2007 is regarded as protocol since this table contains sufficient information for carrying out measurements on a given material: for 29 of 36 measurements, the relevant landmark points are given. Together with the other information summarized in the study design, researchers should be able to reliably reproduces the data collection process.

### Assay specifications
In the OBI ontology, assays are understood as the smallest units of scientific analysis. Thus, cranial and mandibular measurements are assays. In fact, assays are part of the study design execution and not part of the study design. The study design just contains several instances of the class 'Investigation assay specification’.
 
While the protocol contains information on what landmark points are used for a measurement, the assay specifications relate directly to the landmark point classes (in the OBO version of the FMA they are subclasses of "Anatomical point of skull"). In the example above, the Glabella and Opisthocranion are necessary for measuring the maximum cranial length (GOL). Additionally, the landmark definitions from Burns 2007 are added as descriptions to the Glabella and Opisthocranion classes, so that FrCranMetr contains exact definitions of all landmarks used.

Unfortunately, for some measurements no landmarks points are defined. For example, the angle of the mandible (MAN) or the mid-orbital width (MOW). In these cases, the assay specification does not relate to other classes and the researcher must perform the measurements according to their description alone.

### Skeletal material requirements
There is a skeletal material requirement for each measurement. The skeletal material requirements are technically relevant for the RDFBones software which automatically pre-screens the skeletal inventories for suitable material.
 
While the specimen collection objective specifies which skeletal elements are potential specimen, for example a set of frontal and occipital bones in the case of GOL, the skeletal material requirements specify in which state the skeletal elements should be preserved. In the [skeletal inventories](https://github.com/RDFBones/RDFBones-O/wiki/Skeletal-inventories), two kinds of states of skeletal elements are recorded: completeness in two states and taphonomic state. For example, the ValueSpecification.FrCranMetr.GOL has the label 'complete'. Hence, the skeletal elements that are potential specimen should be 'complete' and not 'partly present'. See [specimen collection](https://github.com/RDFBones/CranioMetrics/wiki/Specimen-collection) for further information.

The skeletal material requirements define which skeletal elements, i. e. which bones, are suitable material for this type of investigation. In case of maximum cranial length (GOL), the Glabella and the Opisthocranion must be present to measure GOL. Since the Glabella is located on the frontal bone and the Opisthocranion on the occipital bone, the _SkeletalMaterialRequirement.GOL_ determines that a set of (complete) frontal and occipital bones is required to measure maximum cranial length. 

### Specimen collection objectives
The skeletal material requirements specify which bones are required to carry out an assay. But this information is not sufficient. Consider the maximum cranial length (GOL): according to the _SkeletalMaterialRequirement.GOL_, a set of frontal and occipital bones is required. But if you have a complete frontal and a complete occipital bone, you cannot measure GOL since you do not know the concrete position the bones once had within the skull. Hence, the specimen collection objective states that the researcher has to select material which fulfills the skeletal requirements and allows cranial measurements. See [specimen collection](https://github.com/RDFBones/CranioMetrics/wiki/Specimen-collection) for further information. [The GOL is not really a good example since you cannot even define the Opisthocranion on a separate occipital bone]

### Specification of generated data
In a FrCranMetr investigation, only one type of data is generated: skull measurements. Skull measurements are scalar measurement data of type xsd:NonNegativeInteger because they are given in millimeter and not in centimeter.  
