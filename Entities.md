Entities are your connected smart devices that send and receive information using a message broker. 
Entities have the following properties: a Name, a Broker, a Topic and a set of Attributes.

Attributes are what define the structure and the type of information in the messages the Entity sends via the Broker.

You can configure an Entity in HA-Auto using the syntax in the following example:
```yaml
entity:
    name: robot_cleaner
    topic: "bedroom.robot_cleaner"
    broker: upstairs_broker
    attributes:
        - battery: float,
        - cleaning_mode: string,
        - on: bool,
        - destinations: list,
        - location: {
            - x: int,
            - y: int
        }
```

- **name:** The name for the Entity. Should start with a letter, can contain only letters, numbers and underscores.
- **topic:** The Topic in the Broker used by the Entity to send and receive messages. Note that `/` should be 
  substituted with `.` (e.g: `bedroom/aircondition` -> `bedroom.aircondition`).
- **broker:** The name property of a previously defined Broker which the Entity uses to communicate.
- **attributes:** Attributes have a name and a type. As can be seen in the above example, HA-Auto supports 
  `int`, `float`, `string`, `bool`, `list` and dictionary types. Note that nested dictionaries are also supported.
