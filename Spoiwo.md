### Overview

Spoiwo is an open-source library for functional-style spreadsheet generation in Scala. It was started as a wrapper over Apache POI and while the XLSX generation is still at its core, the library has been rectified to support number of other spreadsheet representations (including CSV and HTML).

The library tries to address the issues Scala developers face when using spreadsheet libraries for Java and which are representing a highly non-functional way in which the spreadsheets need to be generated (mutable state, enforced indexes, execution order dependency). To address this issues SPOIWO introduces its own spreadsheet model with the number of wrapping classes and caches enabling an efficient report generation. 

### Problems with POI

* **Mutability** - in Apache POI the spreadsheet model is implemented as a collection of the Java POJO beans, each of them being a highly mutable entity with multiple *getters* and *setters*. This provides the ability to change the internal state of the objects after their construction which shouldn't be required for the reports generation and has multiple serious implication (including greater complexity and lack of threat safety). 