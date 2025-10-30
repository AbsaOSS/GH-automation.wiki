# Requirements, Specification, Evolution Roadmap

(All the examples are meant as input parameters for the _GH-automation_ action within a GitHub workflow - job - step.)

## Useless prototype / POC
* Runs on schedule
* Runs on dispatch
* The subject of the action is a GitHub issue (or a set of them)
* Input
  * Project test field
  * Project test field value
  * Project target field
  * Project target field value
* Recognizes keywords
  * @unassigned
  * Iteration: @current,@previous,@next 
  * Date: @today, @yesterday, @tomorrow,…
* Output
  * Target field
  * Assigned value (decoded keyword)
* Executes the change on the subject issue, chaning the value of the target field to the desired value if `test-field == test-value`.

**Behavior:**

If the test field equals the test value, target field is assigned the target value. Example (moving the Issue from previous sprint into a current one):

```
test-field: Sprint
test-value: @previous
target-field: Sprint
target-value: @current
```

## First use

* Expressions support in test condition
* Expression allows comparison and logical operators
* Ideally expression allows an `in` and `not in` operators too

**Example (actual really usable move of issue to next spring):

```
condition: `Sprint`== @previous && !(`Status` in ('Backlog`,'Done'))
target-field: Sprint
target-value: @current
```

## Advanced processing

* Expressions in target value
* Arithmetical operators in expressions
* Maybe assignment operators
  * This would allow multiple assignments per one execution greatly inceasing effiency
  * 