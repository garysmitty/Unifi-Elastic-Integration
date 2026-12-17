{{- generatedHeader }}
# UniFi Network Integration for Elastic

## Overview

The UniFi integration collects the events that UniFi Network, UniFi OS and UniFi Protect send over syslog in Common Event Format (CEF), and the plain syslog lines from UniFi gateways, access points and switches. It parses them into the Elastic Common Schema (ECS).

### Compatibility

This integration has been tested with UniFi Network 11.1, UniFi OS 6.0 and UniFi Protect 7.4.

### How it works

UniFi Network, UniFi OS and UniFi Protect forward events to a syslog server. Elastic Agent listens for these messages on a UDP or TCP port and sends them to the `unifi.network` data stream. Its ingest pipeline parses CEF events and plain syslog lines, maps the fields of supported UniFi Network categories (VPN, Client Devices and Audit), and reroutes UniFi OS and UniFi Protect events to the `unifi.os` and `unifi.protect` data streams, where their fields are mapped. Unmapped CEF fields are kept in `unifi.extensions`.

## What data does this integration collect?

The integration collects the following types of events:

* `network`: All UniFi Network events, such as VPN, Client Devices and Audit events, and the syslog lines from UniFi devices.
* `os`: UniFi OS events, such as admin VPN connections.
* `protect`: UniFi Protect events, such as motion and smart detections.

## What do I need to use this integration?

* An Elastic deployment and an Elastic Agent that the UniFi console can reach over the network.
* A UniFi console running UniFi Network with SIEM/syslog forwarding available.

## How do I deploy this integration?

### Agent-based deployment

Elastic Agent must be installed. For more details, check the Elastic Agent [installation instructions](https://www.elastic.co/guide/en/fleet/current/elastic-agent-installation.html). You can install only one Elastic Agent per host.

Elastic Agent is required to receive the syslog messages and ship the data to Elastic, where the events are processed by the integration's ingest pipelines.

### Set up steps in UniFi Network

1. In UniFi Network, open **Settings** → **Control Plane** → **Integrations**.
2. Enable SIEM server (syslog) forwarding and select the event categories to send. Enable debug logs to also send the syslog of your gateway, access points and switches.
3. Set the server address to the Elastic Agent host and the port to the one configured in the integration (default `9514`).

### Set up steps in UniFi OS

1. In UniFi OS, open the SIEM server (syslog) settings of the console.
2. Set the same server address and port as for UniFi Network.

### Set up steps in UniFi Protect

1. In UniFi Protect, open the SIEM server (syslog) settings and select the events to send.
2. Set the same server address and port as for UniFi Network.

### Set up steps in Kibana

1. In Kibana, go to **Management** → **Integrations** and search for **UniFi**.
2. Click **Add UniFi Network Integration**.
3. Enable the UDP or TCP input, and set **Listen Address** (use `0.0.0.0` to accept messages from other hosts) and **Listen Port**.
4. Save the integration and add it to the agent policy of the Elastic Agent that receives the logs.

### Validation

Connect to or disconnect from a UniFi VPN, then open **Discover** and filter on `data_stream.dataset : "unifi.network"`. Use the test button of the UniFi OS SIEM settings to check `unifi.os`.

## Troubleshooting

- No data is being collected: Check that the listen address is not `localhost` when UniFi sends from another host, and that firewalls allow the chosen port.
- Events have `event.kind: pipeline_error`: Enable **Preserve original event** and check `error.message` and `event.original` for the message that failed to parse.

## Performance and scaling

For more information on architectures that can be used for scaling this integration, check the [Ingest Architectures](https://www.elastic.co/docs/manage-data/ingest/ingest-reference-architectures) documentation.

## Reference

### Inputs used

{{ inputDocs }}

### Data streams

#### network

The `network` data stream receives all UniFi syslog messages. UniFi OS and UniFi Protect events are rerouted to the `os` and `protect` data streams; everything else stays here.

For all categories, session duration and data usage are mapped to ECS fields:

* `event.duration` is parsed from the duration UniFi reports, such as `9h 28m`. On events with a duration, `event.end` is the event time and `event.start` is `event.end` minus the duration. UniFi rounds durations, so `event.start` is approximate.
* UniFi reports data usage from the client's point of view, so data sent by the client (up) is in `source.bytes`, data it received (down) is in `destination.bytes`, and the total is in `network.bytes`. Values such as `193.10 MB` are converted using 1024-based units.
* A value that cannot be parsed is kept in `unifi.extensions`.

VPN events: the VPN client is the source and the VPN server is the destination. The VPN client's name is in `host.name`; UniFi does not send the user, so `user.name` is not set. VPN details are in `unifi.vpn.*`.

Client Devices events (WiFi and wired client connects, disconnects and roams): the client is described with `host.*` fields. `host.name` is the client alias shown in UniFi, and `host.hostname` is the hostname the client reports. The client's IP and MAC address are also in `source.ip` and `source.mac`. The access point or switch the client connects to is in `unifi.device.*`, and the one it was last connected to (on roams and disconnects) is in `unifi.last_device.*`. MAC addresses use the ECS format, such as `00-00-5E-00-53-01`.

Audit events: the admin is in `user.name`, and how they accessed UniFi Network in `unifi.access_method`.

Device syslog lines: the sending device's hostname is in `observer.hostname`, and the program in `process.name` and `process.pid`. Access points and switches also report their MAC address, model and firmware in `observer.mac`, `observer.product` and `observer.version`. The syslog timestamp has no year or timezone, so `@timestamp` is the time Elastic Agent received the line.

##### network fields

{{ fields "network" }}

##### network sample event

{{ event "network" }}

#### os

The `os` data stream provides UniFi OS events. The console that sent the event is in `observer.*`, and its model in `unifi.console.model`. UniFi OS sends the admin and their source IP only in the message, so they are parsed from it into `user.name` and `source.ip`, and `source.ip` is enriched with GeoIP and ASN data in `source.geo.*` and `source.as.*`.

##### os fields

{{ fields "os" }}

#### protect

The `protect` data stream provides UniFi Protect events, such as motion and smart detections. `@timestamp` is the detection time Protect reports, the Protect console is in `observer.*`, the Protect event ID is in `event.id`, and the event type is in `unifi.protect.event_type`. The camera and what it detected are parsed from the message into `unifi.protect.camera` and `unifi.protect.detection`.

##### protect fields

{{ fields "protect" }}
