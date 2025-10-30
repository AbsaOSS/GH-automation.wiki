# Requirements, Specification, Evolution Roadmap

## Useless prototype / POC
* Runs on schedule
* Runs on dispatch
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
* Condition value
  * Assigned value (decoded keyword)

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
condition: `Sprint`==@previous AND `Status` not in ('Backlog`,'Done')

```