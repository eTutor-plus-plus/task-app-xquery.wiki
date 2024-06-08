## Task Group

Task groups consist of two sets of XML-documents. One set for Diagnose (and Run)-Evaluation and one set for Submission-Evaluation.

## Task

A task always belongs to a task group. The following information is recorded for a task:

* **Maximum Points**: The maximum reachable points.
* **Solution**: The solution XQuery-statement. The query can access the task-groups' XML-document by accessing the `etutor.xml` file. The app will automatically replace this string with the appropriate diagnose- or submit-document during evaluation.
* **Sorting**: If sorting is specified, XPath expressions can be defined here that select XML nodes that must be sorted correctly. The sorting is based on the sorting in the sample solution.
* **Penalty points**: Penalty points for various error categories. For details on error categories see the appropriate [Wiki-page](https://github.com/eTutor-plus-plus/task-app-xquery/wiki/Error%E2%80%90Categories).