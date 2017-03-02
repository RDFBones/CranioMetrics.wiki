Carrying out measurements on human skulls is regarded as an [investigation](https://github.com/RDFBones/RDFBones-O/wiki/Investigations) in the framework of RDFBones because the measurements are carried out to obtain a clearly defined output, i. e. skull measurements. Each instance of Investigation.FrCranMetr corresponds to the craniometric examination of a single human skull. If a research project aims at analysing the craniometric data of n skulls, the project comprises n investigations.


[[/Graphs_FrCranMetr/GeneralStructure.jpg]]

Each FrCranMetr investigation has four sub-processes:

* [Investigation planning](https://github.com/RDFBones/CranioMetrics/wiki/Investigation-Planning)
* [Investigation execution](https://github.com/RDFBones/CranioMetrics/wiki/Study-design-execution) (known as study design execution)
* [Drawing a conclusion](https://github.com/RDFBones/CranioMetrics/wiki/Conclusion)
* Documenting

A FrCranMetr investigation always starts with the planning phase. In this phase, researchers agree to carry out a FrCranMetr investigation on a human skull. They specify why this skull  research plan based on the general study design for FrCranMetr. For further information see [investigation planning](https://github.com/RDFBones/CranioMetrics/wiki/Investigation-planning).

In the next step, the research plan is executed. Suitable material for the sample is selected and data are collected. For further information see [investigation execution](https://github.com/RDFBones/CranioMetrics/wiki/Study-design-execution).

Most investigations end with a conclusion which gives an answer to the formulated research question or refers to the tested hypothesis. But in case of FrCranMetr, there is no testable hypothesis and therefore no conclusion. A FrCranMetr investigation is carried out just to obtain skull measurements. Using these data sets for ancestry estimation with FORDISC, for instance, requires another extension. However, there is a class Conclusion.FrCranMetr since the RDFBones software assumes that every investigation has its conclusion. In this way, the GUI (graphical user interface) of the software can adapt generically to each extension. Thus, Conclusion.FrCranMetr is just a dummy-class.

The documenting class relates an investigation to published articles, for instance, or to books or scientific reports about this investigation. For these documents, an instance of one of the subclasses of bibo:document is created which is then referenced by the object property isMentioned. See [documents](https://github.com/RDFBones/RDFBones-O/wiki/Documents) for further information.

### Clarifying the notion of “investigation”, “study design” and “study design execution”
