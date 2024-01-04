# sensors_publisher.py
This script publishes sensor data to an MQTT broker using the Paho MQTT client. The data is published on different topics and is generated within the script itself.

## Dependencies
- `paho.mqtt.client`: The Paho MQTT Python client library which provides a client class for interacting with MQTT brokers.
- `time`: The Python time module to control the frequency of data publishing.
- `random`: The Python random module to generate random sensor data.

## MQTT Client Configuration

The MQTT client is configured with a client ID, transport protocol, and MQTT version. It also sets up TLS for secure communication and provides a username and password for authentication with the broker.

```python
client = mqtt.Client(client_id="publishSensors",
                     transport='tcp',
                     protocol=mqtt.MQTTv5)

client.tls_set(tls_version=mqtt.ssl.PROTOCOL_TLS)
client.username_pw_set("VinzRoosen", "cnVlz@QoG2vTTvyO")
```

## MQTT Broker
The MQTT broker is specified by its URL and the TCP port number is 8883.

```python
broker = "c38b2e0d43aa445da282c1637c3c0410.s1.eu.hivemq.cloud"
port_tcp = 8883
```

## Connection
The script connects to the MQTT broker and sets up a callback function on_connect to handle the connection result. If the connection is successful, a global flag connected is set to True.

```python
client.connect(broker, port=port_tcp, clean_start=mqtt.MQTT_CLEAN_START_FIRST_ONLY, keepalive=60)

connected = False
def on_connect(client, userdata, flags, rc, properties=None):
    global connected
    if rc == 0:
        print("Connected to MQTT Broker!")
        connected = True
    else:
        print("Failed to connect, return code %d\n", rc)
client.on_connect = on_connect
```

### Main Loop
The script enters an infinite loop where it generates and publishes sensor data every 2 seconds. The data includes:
* Heartbeat: A random integer between 150 and 185.
* Steps: A constant value of 1.
* GPS: Random latitude and longitude values.
* Accelerometer: Random acceleration values for x, y, and z axes.
The data is only published if the connected flag is True.

```python
while True:
    time.sleep(2)

    # hartslag
    heartbeat = random.randint(150, 185)
    if connected:
        client.publish("sensors/heartbeat", str(heartbeat), qos=0)

    # stappentellerg
    steps = 1
    if connected:
        client.publish("sensors/steps", str(steps), qos=0)

    # GPS
    latitude = round(random.uniform(-90, 90),2)
    longitude = round(random.uniform(-180, 180),2)
    if connected:
        client.publish("sensors/gps", f"{latitude},{longitude}", qos=0)

    # accelerometer
    acceleration_x = round(random.uniform(0, 1),3)
    acceleration_y = round(random.uniform(0, 1),3)
    acceleration_z = round(random.uniform(0, 1),3)
    if connected:
```