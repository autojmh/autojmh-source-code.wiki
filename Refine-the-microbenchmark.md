In STEP 3 **AutoJMH** achieved a code that compiles and runs without exceptions. However, the generated code is affected by DCE. Also, after the first execution, the list gets sorted, changing the performance of the code. More tweaks are needed in order to achieve a good microbenchmark.

### Avoid DCE
The code in STEP 2 still have some issues. The statement being bechmarked is going to be partially removed as dead code. Since no one is using the value of variable `a`, only the call to `gnomesort` will be made and the computations `Math.log(n * n / 2)` will be removed. **AutoJMH** is able to detect this by performing a [liveness analysis](https://en.wikipedia.org/wiki/Live_variable_analysis) in both the original code and the resulting microbenchmark so far. Then it ensures that all variables live in the original code, are still live in the microbenchmark by adding a final `return` to the microbenchmark or consuming it with a JMH black hole:

    @State(Scope.Thread)
    public class org_packagename_YourClassName_348 {
        int n;
        List<Integer> list;

        private static int gnomesort(List<Integer> ar) {
            int i = 0; int k = 0;
            while (i < ar.size()) {
                if (i == 0 || ar.get(i-1) <= ar.get(i)) i++;
                else { int tmp = ar.get(i); ar.set(i, ar.get(i-1)); ar.set(--i, tmp); }
                k++;
            }
            return k;
        }

        @Setup
        public void setup() {
            Loader loader_348 = new Loader("usr/data/YourClassName_348");
			list = loader_348.readIntegerList();
			n = loader_348.readInt();
        }

        @Benchmark
        public int doBenchmark() {
            int a = (int)Math.log(n * n / 2) * gnomesort(list);
            return a;
        }
    }
> The resulting microbenchmark after the DCE analysis. A final return is added and now the measured segment is not affected by DCE.

### Avoid Transient-State

After the first execution of the microbenchmark, the list gets sorted. This changes the performance of the following executions and forbid us to asses the performance of the case in which the list is not sorted. To ensure that all executions of a microbenchmark performs the same calculations, **AutoJMH** performs an analysis to determine which variables are being changed and adds code to reset them. Currently, there are some limiatations in this analysis. Variables being reset are those being assigned inside the microbenchmark that are also present in an expression of branching statement (`if`, `for`, etc.). Also, mutable object passed as parameters and object whose methods are called. In the current case, the `list` variable is reset by **AutoJMH**. To do so, values are readed from a variable specially created for it:

    @State(Scope.Thread)
    public class org_packagename_YourClassName_348 {
        int n;
        List<Integer> list;
        List<Integer> list___reset;

        private static int gnomesort(List<Integer> ar) {
            int i = 0; int k = 0;
            while (i < ar.size()) {
                if (i == 0 || ar.get(i-1) <= ar.get(i)) i++;
                else { int tmp = ar.get(i); ar.set(i, ar.get(i-1)); ar.set(--i, tmp); }
                k++;
            }
            return k;
        }

        @Setup
        public void setup() {
            Loader loader_348 = new Loader("usr/data/YourClassName_348");
			list___reset = loader_348.readIntegerList();
            list = loader_348.readEmptyList(); 
			n = loader_348.readInt();
        }

        @Setup(Level.Invocation)
        public void resetCode() {
            list.clear(); list.addAll(list___reset);
        }

        @Benchmark
        public int doBenchmark() {
            int a = (int)Math.log(n * n / 2) * gnomesort(list);
            return a;
        }
    }
> FINAL STEP. The microbenchmark is complete.
# Usefulness and feasibility (Discussion)