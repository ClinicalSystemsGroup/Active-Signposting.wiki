# Demo vs Live in SystmOne

Both the Demo and Live environments in SystmOne stores an ID code in XML files when they are exported.
The ID Code (e.g. "ID:533879947") appears at the first line of the XML document and is used to validate that the XML code has not changed since it was exported. We believe that TPP uses algorithms to generate the code based on the _complete contents_ of the XML file. 

Thereby, if the content of the file changes in the slightest, then running the algorithm again would result in a different code and would then _not_ match. SystmOne will reject mis-matches as being code that was "modified outside of SystmOne". 

If TPP uses the same algorithm in the Live environment as in the Demo environment, then the same file, exported at the same time (during the same minute), with exactly the same contents _will_ generate the same ID code in either environment.

Is this is proven, the - in order to import code into SystmOne live, then the entire contents must be identical. This obviously includes the protocol name, category, icon, source, sourceGroup.
