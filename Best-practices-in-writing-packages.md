The Writing R Extensions manual is great, but not exactly bedside reading.  The check tool does an excellent job, but several annoying practices slip through.  Here are a few that most frequently frustrate me.

1. Use message() and warning() to communicate with user in your functions.  Please do not use print()
1. Use INCLUDE instead of DEPENDS for packages providing functions you use internally only.
1. Use a NAMESPACE instead of exporting all your internal functions.
1. Consider following an R style guide, or formatR
1. Include examples in the documentation.  (Provide working illustrations and act as a poor man's unit test).
1. When calling another function internally, such as optim(), pass all the function options up to the user as options with defaults, rather than hard-coding in a certain choice, such as the method for optimization.
1. Consider roxygen documentation for R functions.
1. Consider version management repository like rforge or github.
1. Devtools package and it's wiki are an excellent resource.