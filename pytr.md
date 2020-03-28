# Overview

**pytr** is an interpret language that directly interfaces with [Python agents](https://github.com/dicelab-rhul/pystarworlds). 

## Syntax & Semantics

**pytr** programs are built from a goal sub-goal structure, each goal is formed of a number of condition-action rules. Every program has a top level goal `main` whose rules must be specified at the top of the `.pytr` file, for example:
```
c1(), c2() -> actuator(a1()) # rule 1
-> actuator(a2())            # rule 2 (default)
```

### Goals
A goal is a collection of condition-action rules... **TODO KOSTAS**

The syntax for a goal is as follows:
```
NAME:
  RULE1
  RULE2
  ...
  RULEN
```
where `NAME` is the name of the goal and each `RULEi` is a rule associated with the goal. Rules are grouped with goals based on their indentation. Rules that are part of the top-level goal `main` should not be indented. A simple example is given below:
```
c1(), c2() -> goal1() # rule 1
-> actuator(a2())               # rule 2 (default)
goal1:
    c3() -> actuator(a1())  
```
Here a goal is like a sub-routine, in the above example is the conditions `c1` and `c2` hold execution will be transferred to `goal`, where similarly to the top-level `main` goal, rules will be executed in the order they are defined. It is possible to specify further sub-goals in the same way.

### Rules
Rules in **pytr** vary in complexity, the simplest is the **single-action rule**:
```
C1(), C2(), ..., CN() -> ACT(A())
```
where `Ci` is a condition, `ACT` is an actuator and `A` is an action. Each condition is evaluated in the order that they are defined, if all conditions hold (True) then the agent will attempt the action with the given actuator.

In the example given in goals, we have seen another type of rule, the **sub-goal rule**:
```
C1(), C2(), ..., CN() -> GOAL()
```
`GOAL` is a sub-goal that must be defined elsewhere in the **pytr** program. If all of the conditions hold, rule execution will be transferred to the goal.

Rules may have 0 or more conditions and 0 or more actions. A rule with no conditions is called the **default-rule**:
```
-> ACT(A())
```
the default rule is equivalent to `True -> ACT(A())`. There should only be a single default rule for each goal.
A rule with no actions is called the **do-nothing-rule**:
```
C() ->
```
As the name suggests, it indicates that the agent should not attempt any action.

Multiple actions can be attempted simultaneously with the **multi-action rule**:
```
C1(), C2(), ..., CN() -> ACT1(A1()), ACT2(A2()), ..., ACTN(AN())
```
This type of rule will attempt each action `Ai` via its associated actuator `ACTi`. 

There is currently no support for **multi-goal** or **action-goal** rules.

### Conditions
A condition `C` is a statement that can be True or False. Conditions can be specified with comparison operators, of which the following are supported:
* `X > Y ` - greater than
* `X >= Y` - greater than or equal
* `X < Y ` - less than
* `X <= Y` - less than or equal
* `X == Y` - equal (exact equivalence)
* `X != Y` - not equal

More complex expressions can be expressed using method references, more on this later.

### Actions
An action `A` is a statement that indicates a given action should be attempted by the agent. An action is always wrapped by an an actuator, for example:
```
-> motor(turn(30))
```
the actuator `motor` will attempt the action `turn` 30 degrees. 

### Actuators
An actuator `ACT` has a counter-part that belongs to the [body](TODO) of an agent, the agent attempts actions via its actuators. See the example above.

### More
* Comments: Single-line comments start with `#`, for example `# my comment`.



 