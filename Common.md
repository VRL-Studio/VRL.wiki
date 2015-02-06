# Functions 

## protected void evaluationRequest(Script script);

Called at runtime, script is actually a Groovy data structure which is populated by the Groovy Parser at runtime, right after the evaluation of the ParamInfo annotation, i. e. the option string is evaluated and parsed as Groovy code. This is especially used for type representations to evaluate options for the type.

Example: 
@ParamInfo(name="Foo", options="a=3; b=4")
=>
"a=3; b=4" get's parsed by the Groovy interpreter on the JVM, then set's the properties a and b to 3 respectively 4 in the Groovy data structure with name script, then your type representation calls evaluationRequest to determine e. g. the parameters you supplied in the options string.

Note however, the options string can be any Groovy code.


