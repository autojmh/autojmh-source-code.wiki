These are the **AutoJMH** features:

1. Extract the code of the segment into a JMH microbenchmark.
2. Extract the code code it needs to compile properly:
	1. Any static method
	2. Dynamic methods (with limitations)
	3. Variables declarations for variables of primitive types (`int`, `double` ,  etc.), their class counterparts (`Integer`, `Double`, etc.), `String`, types implementing `Serializable` and collections (`List<>`, `Set<>`) and arrays of any dimentions of all the above mentioned
3. Avoid DCE using one or several of these 3 strategies:
	1. Select one variable to return
	2. Sink values into public fields
	3. Use black hole methods
4. Avoid Constant Folding using fields
5. Keep the microbenchmark in stable state by reseting variables to their original values.
2. Provide initialization values for the variables of the segment by recording the given training execution.
 


1. [Extract the segment] (https://github.com/autojmh/autojmh-source-code/wiki/Extract-the-segment)
2. [Initialize variables] (https://github.com/autojmh/autojmh-source-code/wiki/Initialize-variables)
3. [Refine the microbenchmark](https://github.com/autojmh/autojmh-source-code/wiki/Refine-the-microbenchmark)

