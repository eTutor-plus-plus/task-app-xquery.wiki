This page provides a brief overview of the evaluation logic of the XQuery app.

## 1. Initialization

First, the corresponding XML document is selected depending on the selected execution mode. For execution mode `SUBMIT` the submission-document is used, otherwise the diagnose-document is used. Then the configured [XQuery-Executor](https://github.com/eTutor-plus-plus/task-app-xquery/wiki/XQuery%E2%80%90Executor) is initialized.

## 2. Execution

In the next step, the submission and the solution get executed.

### 2.1. Execution of Submission

In the second step, the submitted XQuery-statement is executed. During execution accesses to `etutor.xml` will be replaced with the path to the correct XML-document. If the submission tries to access a document other than `etutor.xml` or if the submission contains a syntax-error the evaluation will abort and an corresponding error message with a grading of zero points will be returned.

### 2.2. Execution of Solution

If the submission mode is `RUN` the solution will not be executed and the result of the students' solution will be used as solution result for evaluation. Otherwise, the XQuery-solution gets executed.

## 3. Analysis

In order to analyze the XQuery submission. The query results of the submission and the solution get compared.

### 3.1. Analysis of Structure

First, the schema of the solution is generated as a DTD (Document Type Definition). Then the solution of the submission is parsed with the DTD. If an error occurs, the schema of the query result of the submission does not correspond to the schema of the query result of the solution.

### 3.2. Comparison of Documents

After analysis of the document structure the XML-documents of the submission query result and the solution query result get compared. This is done by first generating the diff between the two documents using the Pageseeder DiffX library. The diff (submission result annotated with diff information) then gets converted (with XSLT) to an XML-document that contains the relevant information for comparing the documents (missing nodes, superfluous nodes, missing attributes, superfluous attributes, incorrect node values, incorrect attribute values).

### 3.3. Check sorting

The last step of the analysis is the comparison of the sorting. This is only done, if XPath-expressions are specified for the task. Each XPath-expression is executed on both the submission and the solution result. If the XPath results are not equal (equal length, equal nodes, equal order) the sorting is considered to be wrong (displaced nodes).

## 4. Grading

The achieved points are calculated based on the analysis result. If the schema is not valid, zero points will be awarded. If the submission is fully correct (i.e. no missing nodes, superfluous nodes, ... detected) then the maximum achievable points get awarded. If the schema is valid, but the submission is not correct, points are deducted from the maximum achievable points for each error (for details see [Wiki page](https://github.com/eTutor-plus-plus/task-app-xquery/wiki/Error%E2%80%90Categories) on Error categories). The minimum achievable points is always zero (no negative points possible).

## 5. Report

The level of detail in the report depends on the submission mode and the feedback level.

### 5.1. General Feedback

If the submission mode is `RUN` the general feedback will state whether the syntax is correct or incorrect.
Otherwise, the general feedback states whether the submission is correct or incorrect.

### 5.2. Criteria

The Syntax-criterion is always returned (correct or incorrect).

If the submission mode is not `RUN` and the feedback-level is above zero, then a criterion for the schema will be added if the schema is invalid.

For each error-category an criterion will be added if it is violated and the submission mode is not `RUN` and the feedback-level is above zero. If the submission mode is `SUBMIT` and the feedback level is above zero, only a general and no detailled message will be added.

The submission query result will be added if the submission mode is `RUN` or `DIAGNOSE`.