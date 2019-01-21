# Terminology
- `AssignmentGradeCalc` (aka `gradeCalculations`) will be referred to as "Category" in this document.

## Gradebook Hierarchy Example
Please refer to this diagram as the example data for this document.
![gradebook hierarchy diagram](https://user-images.githubusercontent.com/22162410/51454338-0eaa7f80-1cf9-11e9-983c-569f2b627484.png)


# Creating an assignment
## Syntax
```ts
new EDUPoint.Assignment(isArbitrary: boolean, type: string, assignedScore: number, actualScore?: number, notes?: string)
```

- When creating an assignment that is not on the server, **YOU MUST SET `isArbitrary` to `true`**.
- The `Type` is the name of the [Category](#terminology) that coexists in the parent Course. (For example, "Homework" exists in the [example data](#gradebook-hierarchy-example)). If you do not give a `Type` that exists, calculating the weight score of the `Mark` may be inaccurate.
- Assigned score can also be referred to as "How many points I can get".
- Actual score can also be referred to as "How many points actually got". (Optional)
- Notes is just notes. (Optional)

- To add a name to the assignment, set the property `Assignment.measure?` to a string.

## Adding assignment to the Course
To add an assignment to the course in the example data, consider the following:
```js
const newAssignment = gradebook.courses[0].marks[0].assignments.push(new EDUPoint.Assignment(true, "Homework", 15, 10, ""))
gradebook.courses[0].marks[0].assignments[newAssignment - 1].measure = "Unit 5.4 Reading"
```
I'm adding a new Homework assignment to the first course on the gradebook, titled "Unit 5.4 Reading". Out of the 15 possible points, I only got 10 points.