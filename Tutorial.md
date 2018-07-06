## Phase III - CSP Solving

1. Prepare formal process specification as defined in file _simple_process.dzn_.
2. Run MiniZinc solver by executing the following command in the Command Line:

`minizinc -f fzn-gecode -p 4 process.mzn -d [data file] -a -o [output file]`

3. The generated log can be found in the indicated data file.

## Phase IVa - Process Mining
1. Run Sequence2XES.jar.
2. Insert name of the source log file.
3. Select option 1 - Write XES file.
4. The resulting file is saved as _[filename]-log.xes_. It is ready to be used in the selected process discovery environment.

## Phase IVb - Model Composition
1. Run Sequence2XES.jar.
2. Insert name of the source log file.
3. Select option 2 - Compose BPMN process.
4. The resulting BPMN 2.0 XML file is saved as _[filename]-model.bpmn_.