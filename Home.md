# Overview

CUInSpace Ground Station

The backend sends telemetry data to the frontend in real-time as it receives information from the rocket using the RN2483A radio. Alternatively, we can replay past flown missions that have been recorded.
This is exclusively controlled by the [React frontend](https://github.com/CarletonURocketry/ground-station-ui). This is done using industry standard WebSockets and all data is sent in JSON format for ease of use. See [websocket.json](https://github.com/CarletonURocketry/ground-station/blob/main/static/websocket.json) for an example of data transmission. Numerous clients can connect to the WebSocket and obtain telemetry information from the rocket, notably the UI and the Ground Station RGB Controller.


Here are some reference documents for the radio module we are using:

* [reference manual](https://ww1.microchip.com/downloads/en/DeviceDoc/RN2483-LoRa-Technology-Module-Command-Reference-User-Guide-DS40001784G.pdf)
* [data sheet](http://ww1.microchip.com/downloads/en/devicedoc/50002346c.pdf)

Here are some docs that describe the signals that we deal with:
* [data logging format](https://github.com/CarletonURocketry/ground-station/blob/main/docs/data_logging_format.pdf)
* [radio packet format](https://github.com/CarletonURocketry/ground-station/blob/main/docs/radio_packet_format.pdf) 