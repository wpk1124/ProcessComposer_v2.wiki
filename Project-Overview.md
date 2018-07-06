## Project Structure
* /Sample models - BPMN models used for method evaluation
* /evaluation - results of the performed comparative analysis, including the following files for each sample model:
  * MiniZinc output containing the synthetic process log (*-output.txt)
  * synthetic log converted to XES format (*-log.xes)
  * process mining results (*[heuristic/ilp/inductive]result.png)
  * generated Business Process Graphs (*bpgraph.png)
  * composed process models as BPMN 2.0 XML (*-model.bpmn)
  * composed process models as image files (*-composed.png/*-compresult.png)
* /src - source code of the Java-based process composition application
* Sequence2XES.jar - executable JAR with the application
* process.mzp - MiniZinc project for workflow trace identification, including:
  * constraint-based model (process.mzn)
  * sample process specification (simple_process.dzn)
* structure_id.mzn - MiniZinc constraint-based model for gateway structure identification (executed by the Java application)

## External libraries used in the project
* [JUNG](http://jung.sourceforge.net/) - Java Universal Network/Graph Framework