## Stanford Parser version:
* current build is from 2010 --> complex sentences with parallel workflows or loops are not handled correctly (what do you expect from a program from 2010)
* update will be very time consuming --> the API changed in a major way --> T2P will possibly have to be reconstructed from the ground up again

## Python Script workaround:
* To allow woped to use the new Stanford parser version without having to update the codebase in any major way, a python script was created, which creates a separate server to compute the tree using the new Stanford parser version. The result is returned and the program resumes its work as usual.

## Labels
* Label text crossed over into the next element
* Labels had the wrong content (parts of the sentence that didn't belong)
* Labels could contain special characters like "."

### This has been resolved.

## Work on parallel splits:
* BRANCH: ControlFlowStructures
### Original problem:
* parallel workflows were not being recognized or being interpreted incorrectly.
### Main issues:
* old Stanford parser
* parallel workflows rely heavily on context -->structure of code does not support this
* some marker words for parallel workflows were not being recognized or were treated differently than others
### Findings:
* syntax tree returned by the Stanford parser incorrect --> update version
* updating Stanford parser version will require a lot of time --> newest version much newer than current build
* current Stanford parser returns the correct tree

## Work on loops:
* Large issues on the work of parallel workflows --> loops were deprioritized to create capacity for work on the parallel workflows

## Different kinds of imports:
* BRANCH: FileExtensions
* you can now import all major file types except for .docx and .pptx files


##Work on BPMN:
* It is now possible to create BPMN models on the webclient version of the T2P page

## Further required work:
* looping workflows
* update of the Stanford Parser version

## Konzeptionen: