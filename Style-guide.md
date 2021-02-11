# Branching

Use work item type as a root/folder for the branch, issue number and branch purpose as a name.  
Examples:
- feature/77-train_clothing_recognition_neural_network
- bug/567-neural_network_cannot_find_brown_pants_on_some_people

Feature branch should not contain changes from other feature branches.

# Pull request

Use work item number and short description.  
Example:  
#77 Train clothing recognition neural network

# Code
## Comments

If there are leftovers to be implemented they should be formatted as comment in the following fashion:

`//TODO: <comment> #<number of issue which fixes this, create one if not exists> (<author initials>)`  
e.g.  
`//TODO: Inject logger here #678 (VT) ` 

If there is some information which is not obvious to the reader (e.g. why it was implemented this way) leave the note:  
`//NOTE: <comment> (<author initials>)`  
e.g.  
`//NOTE: http is used because service does not support https (VT)`