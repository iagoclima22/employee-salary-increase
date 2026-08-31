# Employee Salary Increase

A console application in Java that registers a list of employees and applies a percentage salary increase to a specific one, selected by id.

This exercise is part of my studies on object-oriented programming in Java, focusing on the `List` collection and on encapsulation.

## Problem

Read an integer N and then the data (id, name and salary) of N employees. Ids must not repeat.

Then apply an increase of X percent to the salary of a given employee. To do that, the program reads an id and the value of X. If the given id does not exist, a message is shown and the operation is aborted. At the end, the updated list of employees is printed.

The salary must not be changed freely: it can only be raised through a percentage increase operation.

## Concepts practiced

- Encapsulation: `salary` is private and exposed for writing only through `increaseSalary(double percentage)`, so no caller can assign an arbitrary value to it.
- `List` and `ArrayList`: dynamic collection of objects, populated at runtime.
- Wrapper classes (`Integer`, `Double`) as entity fields, since reference types accept `null`.
- Searching a collection with a helper method that returns the object itself instead of a flag, which avoids a second lookup.
- Overriding `toString()` to control how an entity is printed.
- Reading mixed input with `Scanner`, handling the line break left behind by `nextInt()`.

## Domain model

```
Employee
- id: Integer
- name: String
- salary: Double
+ increaseSalary(percentage: double): void
```

## Project structure

```
src/
├── application/
│   └── Program.java     // entry point, input/output
└── entities/
    └── Employee.java    // domain entity
```

## How to run

Requires JDK 17 or newer.

```bash
git clone https://github.com/iagoclima22/employee-salary-increase.git
cd employee-salary-increase/src
javac application/Program.java entities/Employee.java
java application.Program
```

## Example

Input and output when the id exists:

```
How many employees will be registered? 3

Employee #1:
Id: 333
Name: Maria Brown
Salary: 4000.00

Employee #2:
Id: 536
Name: Alex Grey
Salary: 3000.00

Employee #3:
Id: 772
Name: Bob Green
Salary: 5000.00

Enter the employee id that will have salary increase: 536
Enter the percentage: 10.0

List of employees:
333, Maria Brown, 4000.00
536, Alex Grey, 3300.00
772, Bob Green, 5000.00
```

When the id is not found:

```
Enter the employee id that will have salary increase: 776
This id does not exist!

List of employees:
333, Maria Brown, 4000.00
536, Alex Grey, 3000.00
```

## Notes

The default locale is set to `Locale.US` so that decimal values are read and printed with a dot as the separator, regardless of the machine configuration.

---

Exercise from the course *Java e Programação Orientada a Objetos* by Prof. Dr. Nelio Alves (DevSuperior).
