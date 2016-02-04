**AutoJMH** is a tool that given a segment of code inside a program and a training execution, is able to generate JMH microbenchmarks automatically. Please note that it does not generate only the scaffold for you to write the microbechmark, it places code inside the wrapper method, fully generating the microbenchmark.

We start this project because we want to asses the performance of different versions of segments of code belonging to real projects. These segments are in large number and changes constantly due to automated transformations, so it is not feasible to build manually microbenchmarks for them. 

Aterwards, we realize that it could also be used in industry as a mechanism for regression testing.

**AutoJMH** takes two inputs, one segment of code (belonging to an existing program) and one training execution (could be a  unit test run for example) and builds a JMH microbenchmark for the segment. **AutoJMH** works on the assumption that the user wants to measure the performance of the segment under the specific conditions given by the  training execution. This could be seen both as a strength and a limitation since it properly reflects a real usage but at the same time can only reproduce the specific cases in the training execution. 
