# Overview

The backend sends telemetry data to the frontend in real-time as it receives information from the rocket using the
RN2483 radio. Alternatively, we can replay past flown missions that have been recorded.

This is exclusively controlled by the [React frontend][ground-station-ui]. This is done using industry standard web
sockets and all data is sent in JSON format for ease of use. See [websocket.json][ws-json] for an example of data
transmission. Numerous clients can connect to the WebSocket and obtain telemetry information from the rocket.

See the [Development Quick Start][development-quick-start] to learn how to get the backend up and running. 

Here are some reference documents for the radio module we are using:

- [Reference manual][rn-refman]
- [Data sheet][rn-datasheet]

Here are some docs that describe the signals that we deal with:

- [Data logging format][log-fmt]
- [Radio packet format][pkt-fmt]

[ground-station-ui]: https://github.com/CarletonURocketry/ground-station-ui
[ws-json]: https://github.com/CarletonURocketry/ground-station/blob/main/static/websocket.json
[development-quick-start]: https://github.com/CarletonURocketry/ground-station/wiki/Development-Quick-Start
[rn-refman]: https://ww1.microchip.com/downloads/en/DeviceDoc/RN2483-LoRa-Technology-Module-Command-Reference-User-Guide-DS40001784G.pdf
[rn-datasheet]: http://ww1.microchip.com/downloads/en/devicedoc/50002346c.pdf
[log-fmt]: https://github.com/CarletonURocketry/ground-station/blob/main/docs/data_logging_format.pdf
[pkt-fmt]: https://github.com/CarletonURocketry/ground-station/blob/main/docs/radio_packet_format.pdf
