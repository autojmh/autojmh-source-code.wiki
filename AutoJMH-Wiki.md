We start this project because we want to asses the performance of different versions of segments of code belonging to real projects. These segments are in large number and changes constantly due to automated transformations, so it is not feasible to build manually microbenchmarks for them. 

Aterwards, we realize that it could also be used in industry as a mechanism for regression testing.

**AutoJMH** takes two inputs, one segment of code (belonging to an existing program) and one training execution (could be a  unit test run for example) and builds a JMH microbenchmark for the segment. **AutoJMH** works on the assumption that the user wants to measure the performance of the segment under the specific conditions given by the  training execution. This could be seen both as a strength and a limitation since it properly reflects a real usage but at the same time can only reproduce the specific cases in the training execution. 

## Features of *AutoJMH*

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
 
To ilustrate these features, let's take the following hypothetical code:
    
    private static int gnomesort(List<Integer> ar) {
        int i = 0; int k = 0;
        while (i < ar.size()) {
            if (i == 0 || ar.get(i-1) <= ar.get(i)) i++;
            else { int tmp = ar.get(i); ar.set(i, ar.get(i-1)); ar.set(--i, tmp); }
            k++;
        }
        return k;
    }

    //Sorts the list, add 'n' and returns the number 
    //of steps needed to sort the list and do some math with it
    public int addAndSorted(List<Integer> list, int n) {
		n = n < 1 ? 1 : n;
        list.add(n);

        /** @bench-this */
        int a = (int)Math.log(n * n / 2) * myBubbleSort(list);
        
        return a;  
    }
>*Motivation example. Admittedly, is not the most realistic production code, but it will help us describe the functionalities of **AutoJMH** in one shot.* 

We mentioned that **AutoJMH** takes as an input a code segment. We tell the tool the exact segment we want to benchmark using the `/** @bench-this */` javadoc-like comment. The statement following the comment will be benchmarked. In this case is the statement `int a = myCustomSortMethod(list);`. We did not use regular annotations, because you can't just anotate any statement in Java and we wanted to create microbenchmarks for any statement.

