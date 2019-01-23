## Terminology
- `AssignmentGradeCalc` (aka `gradeCalculations`) will be referred to as "Category" in this document.

## Gradebook Hierarchy Example
Please refer to this diagram as the example data for this document.
![gradebook hierarchy diagram](https://user-images.githubusercontent.com/22162410/51454338-0eaa7f80-1cf9-11e9-983c-569f2b627484.png)

## Calculate Grade
The accessor is declared as
```js
Mark.prototype.calculateScore()
```

This will return a `number`, however, if there are no assignments that can be graded, this will return a `null`.

Because this is a computed value, the value changes if you add/remove assignment(s) to the Mark.