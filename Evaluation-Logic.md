This page provides a brief overview of the evaluation logic of the XQuery app.

## 1. Initialization

First, the corresponding XML document is selected depending on the selected execution mode. For execution mode `SUBMIT` the submission document is used, otherwise the `DIAGNOSE` document is used. Then the configured XQuery-Processor is initialized.

## 2. Execution

In the next step, the submission and the solution get executed.

### 2.1. Execution of Submission

In the second step, the submitted XQuery-statement is executed. During execution accesses to `etutor.xml` will be replaced with the path to the correct XML-document. If the solution tries to access a document other than `etutor.xml` or if the solution contains a syntax-error the evaluation will abort and return an corresponding error message with a grading of zero points.

### 2.2. Execution of Solution

If the submission mode is `RUN` the solution will not be executed and the result of the students' solution will be used as solution result for evaluation. Otherwise, the XQuery-solution gets executed.

## 3. Analysis

In order to analyze the XQuery submission. The query results of the submission and the solution get compared.

### 3.1. Analysis of Structure

First, the schema of the solution is generated as a DTD (Document Type Definition). Then the solution of the submission is parsed with the DTD. If an error occurs, the schema of the query result of the submission does not correspond to the schema of the query result of the solution.

## 4. Grading

## 5. Report