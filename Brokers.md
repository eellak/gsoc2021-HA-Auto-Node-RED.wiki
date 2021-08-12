The Broker acts as a post office for messages where each device has its own Topic which is basically a mailbox for 
sending and receiving messages. 
HA-Auto supports Brokers using the MQTT, AMQP and Redis message broker protocols.
You can configure a Broker in HA-Auto using the syntax in the following example:
```yaml
mqtt:
    name: upstairs_broker
    host: "192.168.1.5"
    port: 1883
    credentials:
        username: "my_username"
        password: "my_password"
```
- **type:** The first line can be `mqtt`, `amqp` or `redis` according to the Broker type
   - **host:** Host IP address or hostname for the Broker
   - **port:** Broker Port number
   - **credentials:**
      - **username:** Username used for authentication
      - **password:** Password used for authentication
   - **vhost:** Vhost parameter. Only for AMQP brokers
   - **exchange:** (_Optional_) Exchange parameter. Only for AMQP brokers.
   - **db:** (_Optional_) Database number parameter. Only for Redis brokers.
