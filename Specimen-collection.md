During the specimen collection process, the material on which the assays are performed afterwards is selected.
Since a FrCranMetr investigation represents the examination of a single human skull, the specimens which are selected during specimen collection must belong to the same skull.




### Input
The input of the specimen collection process is automatically given by the RDFBones software. For this purpose, the RDFBones software utilises the following elements of the ontology:
+ The restrictions on the object property 'has specified input' determine which skeletal elements can be proposed as potential specimen by the software.
+ The classes SkeletalMaterialRequirement and ValueSpecification specify that all only complete skeletal elements 
Querying the ontology along this line, the software automatically pre-screens the skeletal inventories for potential specimen.

In case of the measurement GOL, only complete ... are potential specimen. All instances within the range of the skeletal material specification which satisfy these criteria are automatically given as input.
The restrictions on the 'has specified input' property and the skeletal material requirement ensure that the specimen collection process fulfils the corresponding specimen collection objective.

### Output
On the other hand, the researcher defines the output of the specimen collection process by examining the suggested material and selecting only the material which is suitable. For the suitable material, instances of Specimen.GOL, for instance, are created.
