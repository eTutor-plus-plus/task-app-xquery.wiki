Error categories represent possible categories of errors in queries. These errors are analyzed by the app as soon as it is ensured that both the sample solution and the solution to be analyzed are syntactically correct and executable.

The following error categories exist:

* **Missing Node**: XML-nodes that are contained in the solution result, but not in the submission result.
* **Superfluous Node**: XML-nodes that are contained in the submission result, but not in the solution result.
* **Displaced Node**: XML-nodes that are contained in the submission result, but not at the expected position.
* **Incorrect Text**: XML-nodes that are contained in the submission result, but have a different value than in the solution result.
* **Missing Attribute**: XML-Attributes that are contained in the solution result, but not in the submission result.
* **Superfluous Attribute**: XML-Attributes that are contained in the submission result, but not in the solution result.
* **Incorrect Attribute Value**: XML-Attributes that are contained in the submission result, but have a different value than in the solution result.

When creating a task, for each category a point penalty has to be specified. Furthermore, a grading strategy has to be defined for each error category. The following grading strategies exist:

* **KO**: If an error of a certain category was detected, this is a K.O. criterion for the whole query. The consequence are zero achieved points.
* **GROUP**: An error has to be considered only once for the whole error category when grading.
* **EACH**: Each error has to be considered when grading.