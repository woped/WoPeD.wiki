## Facts:
_Scrum Master: Jonas Trautmann_

_Group: Harun Bajric, Noah Colby, Jannik Steck, Jonas Trautmann_ 

_Period: 10.05.2021 - 12.07.2021_ 

_Sprints: 4 sprints á 2 weeks (Last week for documentation and finishing code)_ 

_Methodologies and frameworks: Scrum_  

## Epic: Work on parallel splits 
_(Sprint 1,2 / Members: Harun Bajric, Noah Colby, Jannik Steck, Jonas Trautmann)_
* BRANCH: ControlFlowStructures

### Original problem:
* Parallel workflows were not being recognized or being interpreted incorrectly.

### Main issues:
* Old Stanford parser
* Parallel workflows rely heavily on context -->structure of code does not support this
* Some marker words for parallel workflows were not being recognized or were treated differently than others or were not specified

### Informations about Stanford Parser version:
* Current build is from 2010 --> complex sentences with parallel workflows or loops are not handled correctly
* Update will be very time consuming --> the API changed in a major way --> T2P will possibly have to be reconstructed from the ground up again

### Findings:
* syntax tree returned by the Stanford parser incorrect --> update version
* updating Stanford parser version will require a lot of time --> newest version much newer than current build
* current Stanford parser returns the correct tree

### Idea:
* Workaround with python-service

### Python Service workaround:
* To allow woped to use the new Stanford parser version without having to update the codebase in any major way, a python script was created, which creates a separate server to compute the tree using the new Stanford parser version. The result is returned and the program resumes its work as usual.
* Input for Service: String
* Output from Service: String

### Work on loops:
* Large issues on the work of parallel workflows --> loops were deprioritized to create capacity for work on the parallel workflows
* Generalized approach in Epic: Conception

### Two transitions in one path:
* Two transitions are shown in one path
* Example Sentence: _The process is registered. The history is checked then the funds are generated while the authorization is tested. The process is completed_
* Generalized approach and more Information in Epic: Conception

## Epic: Labels 
_(Sprint 2 / Members: Harun Bajric, Jonas Trautmann)_
* Label text crossed over into the next element
* Labels had the wrong content (parts of the sentence that didn't belong)
* Labels could contain special characters like "."

## Epic: Different kinds of imports 
_(Sprint 3 / Members: Noah Colby, Jannik Steck)_
* BRANCH: FileExtensions

### Idea
* Extend the file formats of the input text
* In the first step only pdf
* Use of TikaParser --> Parser detects automatically the format --> you only need one method 
* TikaParser: [Link to TikaParser](https://tika.apache.org)

### Problem
* The parser couldn't find docx and pptx

### Solution
* Workaround for the formats docx and pptx --> Woped converts the files (docx, pptx) into a pdf file
* After the file has been read correctly, the converted pdf file is deleted
* You can now import the following file types for Mac and Windows: rtf, txt, doc, docx, ppt, pptx, pdf

## Epic: Work on BPMN 
_(Sprint 3 / Members: Jonas Trautmann)_
* It is now possible to create BPMN models on the webclient version of the T2P page

## Epic: Conception 
_(Sprint 4 / Members: Jannik Steck)_
* There are conceptions for loops and parallel splits
* Information: The conceptions are in german
* The two Conceptions are in the last comment: [conception](https://github.com/tfreytag/WoPeD/issues/115)

## Epic: Secondary task 
_(Sprint 4 / Members: Jannik Steck, Jonas Trautmann)_
* Wrong error message by header "URL-Fehler" --> wrong mapping by message --> change mapping
* Code-Refactoring

## Further required work
* Implement concepts (Epic: Conception)
* Update of the Stanford Parser version
* Bpmn
* Continue improve Parallelism