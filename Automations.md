Automations allow the execution of a set of actions when a condition is met. 
Actions are performed by sending messages to Entities. 

You can configure an Automation in HA-Auto using the syntax in the following example:
```yaml
automation:
    name: start_aircondition
    condition: ((thermometer.temperature > 32) AND (humidity.humidity > 30)) AND (aircondition.on NOT true)
    enabled: true
    continuous: false
    actions:
        - aircondition.temperature:  25.0
        - aircondition.mode:  "cool"
        - aircondition.on:  true
```
- **name:** The name for the Automation. Should start with a letter, can contain only letters, numbers and underscores.
- **condition:** The condition used to determine if actions should be run. 
  See [Writing Conditions](#writing-conditions) for more information.
- **enabled:** Whether the Automation should be run or not.
- **continuous:** Whether the Automation should automatically remain enabled once its actions have been executed.
- **actions:** The actions that should be run once the condition is met. 
  See [Writing Actions](#writing-actions) for more information.

## Writing Conditions

HA-Auto Conditions are very similar to conditions in imperative programming languages such as Python, Java, C++
or JavaScript. You can use Entity Attributes in a condition just like a variable by inserting it in the condition
as such: <i>entity_name.attribute_name.</i>


### Condition Formatting:

You can combine two conditions into a more complex one using logical operators. A HA-Auto condition looks like this:

```(condition_1) LOGICAL_OP (condition_2)```

Make sure to not forget the parenthesis. Also, note that currently HA-Auto only supports grouping conditions with
logical operators in pairs. This means that an expression like:

```condition_1 AND condition_2 AND condition_3```

will have to be rephrased to an equivalent like:

```((condition_1) AND (condition_2)) AND (condition_3)```


### Lists and Dictionaries:

HA-Auto has support for Lists and Dictionaries and even nesting them. However, for now the use of lists and
dictionaries in conditions are treated as full objects and their individual elements cannot be accessed and used in
conditions. This means that you can compare a List to a full other List, but cannot compare individual list items.
Similarly, you can compare a full dictionary to another but cannot use individual dictionary items in conditions.


### List of operators:

- **String Operators:** `~`, `!~`, `==`, `!=`
- **Numeric Operators:** `>`, `<`, `==`, `!=`
- **Boolean / Logical Operators:** `AND`, `OR`, `NOT`, `XOR`, `NOR`, `XNOR`, `NAND`
- **List and Dictionary Operators:** `==`, `!=`


### Example Conditions:

Bellow you will find some example conditions for HA-Auto. You can find more by visiting the examples folder in the
HA-Auto repository <a href="https://github.com/eellak/gsoc2021-HA-Auto-Node-RED">here</a>.


- ```(bedroom_humidity.humidity < 0.3) AND (bedroom_humidifier.state == 0)```
- ```((bedroom_human_detector.position != []) AND (bedroom_thermometer.temperature < 27.5)) AND (bedroom_thermostat.state == 0)```


## Writing Actions

Actions are essentially messages to actuators in your HA-Auto setup such as air conditioners, lights or speakers.
Each action takes a single line and follows the following format:

```yaml
- entity_name.attribute_name: object
```

Where object can be a string, number, boolean (true/false), list or dictionary. Actions must be separated by a comma
and a change of line (newline).

### Examples:
```yaml
- aircondition.temperature: 25,
- aircondition.mode: "cool",
- aircondition.on: true
```
