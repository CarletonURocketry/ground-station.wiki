The ground station repository contains the Python code responsible for processing incoming data packets from the rocket into a format that the [ground-station-ui](https://github.com/CarletonURocketry/ground-station-ui) can process.

The main ground-station script (<code><a href="https://github.com/CarletonURocketry/ground-station/blob/main/main.py">main.py</code>) starts 3 processes. One for handling incoming and outgoing serial data (SerialManager), one for processing commands and telemetry data (Telemetry) and one for relaying to and receiving commands from the ground-station-ui over [web sockets](https://www.geeksforgeeks.org/what-is-web-socket-and-how-it-is-different-from-the-http/) (WebSocketHandler)

The processes communicate with each other using shared memory in the form of queues. The queues serve different purposes but are generally used to convey information about the whole stack or to send commands across processes, see [here](https://github.com/CarletonURocketry/ground-station/blob/94ef9825e642d325ae454b91fd3c00f140056226/main.py#L54-L62)

- `serial_status` is used to convey information about the serial connection such as what serial ports are available and which port the [RN2483](https://imaginary-fennel-36b.notion.site/RN2483-556eea5f5cc44a7999ec5aa5f6e4ecec?pvs=25) radio module is connected to. The SerialManager process updates this queue and the Telemetry process reads from it
- `ws_commands` is used to hold commands inputted from the web socket interface. This queue is populated by the WebSocketHandler process and is handled by the `parse_ws_command` function in the main process
    - The `parse_ws_command` function parses commands from the `ws_commands` queue and then redirects the command to either the `serial_ws_commands` or the `telemetry_ws_commands` queues depending on which process the command was for
    - Both `serial_ws_commands` and `telemetry_ws_commands` queues are handled by the SerialManager and Telemetry processes respectively
- `rn2483_radio_input` is not currently in use but could be used to send commands to the radio module onboard the rocket
- `radio_signal_report` contains any signal reports from the rocket (elaborate)
- `rn2483_radio_payloads` contains hexadecimal string payloads from the radio module on board the rocket. This queue is populated by the SerialManager process and is read by the Telemetry process
- `telemetry_json_output` contains the JSON output that is used for the front-end display. This queue is populated by the Telemetry process and is read by the WebSocketHandler process.

The processes run in parallel and each has their own while loop that processes their respective queues

## SerialManager
The SerialManager process is responsible for all data communication over [serial ports](https://en.wikipedia.org/wiki/Serial_port)

The avionics team uses an [RN2483](https://imaginary-fennel-36b.notion.site/RN2483-556eea5f5cc44a7999ec5aa5f6e4ecec?pvs=25) radio module to transmit telemetry data from the rocket over [LoRa](https://imaginary-fennel-36b.notion.site/LoRa-57226d1ad54647ee927ef8cab6c84966?pvs=25) radio. On the ground, we receive this data from (and possibly transmit data in the future to) this module using an [antenna module](https://www.digikey.ca/en/products/detail/te-connectivity-linx/ANT-433-OC-LG-SMA/12158026?utm_adgroup=General&utm_source=google&utm_medium=cpc&utm_campaign=PMax%20Shopping_Product_Zombie%20SKUs&utm_term=&productid=12158026&utm_content=General&utm_id=go_cmp-17855401585_adg-_ad-__dev-m_ext-_prd-12158026_sig-Cj0KCQjw-uK0BhC0ARIsANQtgGPnljvhWXRkwNuKA_VMAicEmRZBb4ZmKhAvjEswYMFtgwmLengaiFkaAv9aEALw_wcB&gad_source=1) connected via serial port using [UART](https://imaginary-fennel-36b.notion.site/UART-44c5681d5a484150be5133e9c734fc16).

After being started, the SerialManager begins an infinite while loop that continually checks for commands (in the form of strings) from the `serial_ws_commands` queue. Two main top-level commands can be processed by the SerialManager

If the command at the head of the queue is just the string `update`, the SerialManager calls the `update_serial_ports` function to scan for open serial ports on the host device. The way it does this is dependent on the host platform and the implementation can be found [here](https://github.com/CarletonURocketry/ground-station/blob/94ef9825e642d325ae454b91fd3c00f140056226/modules/serial/serial_manager.py#L26-L58)

If the command at the head of the queue begins with the string `rn2483`, the SerialManager will either attempt to establish and maintain a connection with a serial port or terminate based on the following logic:
- If the following string in the command is `connect` and no connection has been established the next string will be used to determine how the SerialManager connects with the radio module
  - If the string following `connect` is `test`, the SerialManager spawns a process to emulate a connection with the radio module (<code><a href="https://github.com/CarletonURocketry/ground-station/blob/main/modules/serial/serial_rn2483_emulator.py">serial_rn2483_emulator.py</code>). This is typically done to test the capabilities of the Serial Manager.
  - Otherwise, the SerialManager spawns a process to establish and maintain a connection with the given serial port using the [pySerial](https://pythonhosted.org/pyserial/) library (<code><a href="https://github.com/CarletonURocketry/ground-station/blob/main/modules/serial/serial_rn2483_radio.py">serial_rn2483_radio.py</code>).
- If the following string in the command is `connect` and a connection has already been established, the message `Already connected.` is logged.
- If the following string in the command is `disconnect` and a connection has already been established, the SerialManager terminates the spawned sub-process.
- If the following string in the command is `disconnect` and no connection has been established, the SerialManager warns that there is no active connection

Once a connection has been established either via the emulator or an actual connection, the spawned sub-process will continually populate the `rn2483_radio_payloads` queue with hexadecimal strings representing data packets (if using the emulator, these data packets are purely randomly generated values, if using an actual connection with the radio board, these data packets come from the serial connection).

## Telemetry
The Telemetry process is responsible for processing incoming telemetry data and providing a structured output JSON object that can be read by the WebSocketHandler process to update the front end. 

Similar to the SerialManager process, the Telemetry process begins at infinite while loop after it is started that continually checks for input (in the form of strings) but from 4 different queues. It does so always in the same order and once a queue is empty, it proceeds to check the next one in the order until it has gone through all the queues at which point it starts over.
1. The first queue that is checked is the `telemetry_ws_commands` queue. The beginning of these command strings specifies the command while the rest of the string specifies the parameters for that command. These strings are first parsed into enums representing the specific command - the logic for which can be found in <code><a href="https://github.com/CarletonURocketry/ground-station/blob/main/modules/telemetry/websocket_commands.py">websocket_commands.py</code> - and once the command has been extracted, the command and its parameters are used call the <code><a href="https://github.com/CarletonURocketry/ground-station/blob/94ef9825e642d325ae454b91fd3c00f140056226/modules/telemetry/telemetry.py#L165-L208">execute_command</code> function which is further documented [below](#websocket-commands).
2. The second queue that is checked is the `radio_signal_report` queue. This currently just logs any incoming radio signal data and nothing else
3. The third queue that is checked is the `serial_status` queue. This queue contains updates about available serial ports and the connection status of the radio module reported by the SerialManager process. This information is processed by the `parse_serial_status` method which updates corresponding fields in the Telemetry process. Finally, the <code><a href="https://github.com/CarletonURocketry/ground-station/blob/94ef9825e642d325ae454b91fd3c00f140056226/modules/telemetry/telemetry.py#L129-L138">update_websocket</code> function is called to [update the front end](#updating-the-front-end)
4. The fourth queue that is checked depends on whether a mission file is being played back or not. If a [mission file is being played back](#replaying-a-mission-file) the Telemetry process reads input from the `replay_output` queue (not shared between processes) which would be populated with the contents of a `.mission` file. Otherwise, input is read from the `radio_payloads` queue which would be populated with the output from the [SerialManager](#SerialManager) process. In both cases, each element in the queue represents a single transmission from the rocket in the form of a hexadecimal string, these strings are used to call the <code><a href="https://github.com/CarletonURocketry/ground-station/blob/94ef9825e642d325ae454b91fd3c00f140056226/modules/telemetry/telemetry.py#L292-L299">process_transmission</code> function where transmissions are [decoded to readable data packets](#parsing-transmissions). These data packets are used to update the Telemetry process' `TelemetryData` object which stores the last few copies of received data blocks. Finally, the <code><a href="https://github.com/CarletonURocketry/ground-station/blob/94ef9825e642d325ae454b91fd3c00f140056226/modules/telemetry/telemetry.py#L129-L138">update_websocket</code> function is called to [update the front end](#updating-the-front-end)

### Parsing transmissions
The current packet spec version is v1 so any references to functions or practices refer to this specific version.

Each transmission read from either the `replay_output` queue or the `radio_payloads` queue is passed into the `parse_rn2483_transmission` function from the `utils.py` file within the telemetry module. From the spec linked above, we know that a transmission packet contains a single header packet header and one or more data blocks. 

The first step of parsing transmissions is to extract and decode the packet header. The packet header will always be 32 characters long so we can get the first 32 characters from the transmission and create a `PacketHeader` object from it. The packet header contains metadata about the transmission such as the callsign that was used to transmit the packet, the packet spec version and its length.

Once the packet header has been extracted, the remaining characters make up the data blocks of the transmission so we continue to process the transmission until we've read all of the characters. Remember that there can be multiple data blocks within each transmission, so each data block is prefaced by 8 characters that make up the data block header (this is also the first 8 characters of the transmission after the packet header has been removed). The data block header contains information about the data block's length, type, subtype and intended destination. This information, in addition to the packet spec version and the hexadecimal contents of the data block, is used to call the `parse_radio_block` function.

The `parse_radio_block` function first extracts the data block subtype from the data block header. Each data block subtype has its own packet format outlined [here](https://github.com/CarletonURocketry/telemetry-format/blob/gh-pages/radio_packet_format.pdf). This allows us to determine how to decode and extract information from encoded data packets. Once the subtype has been determined, we call the static `parse` function from `data_block.py` using the data block subtype and contents still in hexadecimal format. The `parse` function uses the `from_bytes` method for the corresponding data block subtype to decode the remaining hex contents of the transmission and returns a DataBlock class instance whose specific attributes are populated using the values from the transmission.

A dict representation of the DataBlock class instance is used to create a `ParsedBlock` instance which gets returned by `parse_radio_block`. The above process repeats until no more blocks are remaining in the transmission at which point a `ParsedTransmission` instance is created containing the packet header and all `ParsedBlock`s from the transmission.

Once the transmission has finished being parsed, the data is used to update the `TelemetryData` instance of the `Telemetry` process. The `TelemetryData` class maintains a record of the last few data packets received and also contains the output specification for the `Telemetry` process.

### Updating the front end
Since the [WebSocketHandler](#websockethandler) process periodically checks its `telemetry_json_output` queue, updating the front-end on the `Telemetry` process' side is as simple as adding JSON output to the `telemetry_json_output` queue.

## WebSocketHandler
The WebSocketHandler process is the simplest of the three. It is responsible for starting the web socket server that allows for communication between the three processes. It is also responsible for serving the web page where commands can be sent and data can be displayed. When the web page is opened it establishes a connection with the web socket server. This allows for bi-directional communication between the web page and the web socket server

After the web socket server is started, the WebSocketHandler process periodically checks for JSON output from the `Telemetry` process in its `telemetry_json_output` queue. This periodic check waits until the queue is populated with some JSON output before taking that output and writing it to all connected clients.

## WebSocket commands
The ground-station backend supports a set of commands that can be executed via the `WebSockerHandler` or `ground-station-ui` web interfaces. These commands are listed below and are categorized based on the process they affect. The full syntax for each command will be listed within their respective categories.

### Main commands
These commands are processed by the main process and require no prefix
- `shutdown` - Shuts down the ground-station backend

### SerialManager commands
These commands are processed by the `SerialManager` process and begin with the string "serial"
#### General commands
- `serial update` - Updates the list of available serial ports that the `SerialManager` process can interact with

#### rn2483 radio commands
- `serial rn2483_radio connect <port>` - Connect to serial port `<port>`. If `<port>` is the string "test", an instance of `SerialRN2483Emulator` is spawned to emulate a serial port connection. If a connection is already established, `SerialManager` will log that it is already connected
- `serial rn2483_radio disconnect` - Terminates any active connection if one exists. If no connection exists `SerialManager` will warn that it is already disconnected


### Telemetry commands
These commands are processed by the `Telemetry` process and begin with the string "telemetry"
#### General commands
- `telemetry update` - Updates the list of missions in the `Telemetry` process' internal list. NOTE: Mission files should be placed in the `missions` directory and end in `.mission`

#### Replay commands
- `telemetry replay play <mission file name>` - Starts a replay of the mission file with the file name `<mission file name>.mission`
- `telemetry replay pause` - Pauses the currently running mission replay (sets replay speed to 0)
- `telemetry replay resume` - Resumes the currently running mission replay (sets replay speed to last played speed)
- `telemetry replay speed <speed>` - Sets speed of currently running mission replay (speed should be a float value) (not currently working)
- `telemetry replay stop` - Stops the currently running mission replay

#### Recording commands
These commands are not currently implemented
- `telemetry record start <mission file name>` - Starts recording incoming data into a file with the name `<mission file name>.mission`
- `telemetry record stop` - Stops recording incoming data
