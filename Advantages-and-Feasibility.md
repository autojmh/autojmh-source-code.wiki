## Advantages

**AutoJMH** is capable of avoiding pitfalls usually made by newcomers to microbenchmarking. Having such a tool can improve the perception engineers have about microbenchmarking in general.

The automatization can reduce the cost of microbenchmarking, allowing a wider audience to use the technique. We envision users detecting bottlenecks using profilers and creating microbenchmarks automatically for them as the code changes.

## Feasibility

We part from some assumptions:

1. The code to be benchmarked exists already and is situated in a larger code base. This means that the user of **AutoJMH** wants to assess the performance of a particular segment of code within a larger system.
2. There is a training execution exercising real behaviors of the system in production.

We claim that is possible to detect all optimizations that the JIT may potentially perform. The JIT is a computer program taking code and data in order to produce an optimized version of the input. On the other hand, **AutoJMH** is also program using the same input. This allow us to detect potential unwanted optimizations and find common tweaks to disable them or at least signal their presence.
