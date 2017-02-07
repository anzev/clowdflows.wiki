# Frontend #

* Stop workflow
* Move to subprocess
* Improved public workflows page (filters, search)
* Showcase workflows (manually picked)
* Tutorial
* Streaming
* Import workflow from json

# Refactoring #
- Consolidate event emitters by object types (pass the object inside a new object together with an action string)

# Backend #
- Compute recommendations in a periodic job

# Optimizations #
- Read/write of values optimization during workflow execution

#Bugs/fix#
- Focus on first input on dialog open
- Scroll to bottom of logger window
- Import json problem (on postgresql) - input/parameter ordering (legacy issue)
