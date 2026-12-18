# Kevin Reeves

I study cybersecurity at ECPI University in Georgia. I came to it through mechatronics, and I’m still interested in the point where a physical system and the software describing it disagree.

## How long can a failed probe look healthy?

I’m building a Raspberry Pi monitoring lab. One question I had was what the dashboard would show if the temperature probe stopped sampling but its controller stayed connected.

In a [four-minute replay](https://github.com/Observare9/sentinel-telemetry), I compared three timeouts against the same 109-second gap. A 90-second timeout gave **19 seconds of warning**. A 120-second timeout missed the gap entirely. The data is simulated. My next check is to pause sampling on an ESP32 and time the alert all the way to the phone.

[See the timeline](https://github.com/Observare9/sentinel-telemetry/blob/main/timeline.svg) · [Read the detection logic](https://github.com/Observare9/sentinel-telemetry/blob/main/sentinel.py) · [Run the local console](https://github.com/Observare9/sensor-console)

## Other questions I’m working on

| Question | Project |
| --- | --- |
| What does a single denied MQTT publish actually prove? | [Sentinel threat model](https://github.com/Observare9/sentinel-threat-model) |
| Can an AI assistant explain a policy finding without seeing the configuration? | [Broker Audit](https://github.com/Observare9/broker-audit) |
| Which permissions should fail a build before a workflow change is merged? | [Workflow Guard](https://github.com/Observare9/workflow-guard) |

I’m interested in embedded security, device reliability and how to test the assumptions behind a security control.
