@'

\# Skyhigh Portfolio Project 5 — Production Monitoring with Prometheus + Grafana



\## Project description



A production-style monitoring stack deployed on AWS to give a team real-time visibility into infrastructure health. Before this project, the team had no dashboards and no alerts — problems were discovered only when customers complained. This stack scrapes system metrics every 15 seconds, visualizes them on live dashboards, and fires alerts before issues become outages, with an independent AWS-level safety net watching the monitoring server itself.



\## Architecture



```mermaid

flowchart LR

&#x20;   A\[skyhigh-target Node Exporter :9100] -->|scraped every 15s| B\[skyhigh-monitor Prometheus :9090]

&#x20;   B --> C\[Grafana :3000 dashboards + alerts]

&#x20;   C -->|alert fires| D\[Webhook webhook.site]

&#x20;   E\[AWS CloudWatch watches monitor CPU] -->|alarm fires| F\[SNS to Email]

```



Prometheus pulls metrics from Node Exporter on the target server over the private VPC network. Grafana visualizes what Prometheus collects and evaluates alert rules against it. A separate CloudWatch alarm watches the monitoring server's own CPU — an independent layer that still works even if the Prometheus/Grafana stack itself goes down.



\## Tech stack



\- \*\*Prometheus\*\* — metrics collection and alert evaluation

\- \*\*Grafana\*\* — dashboards and alert notifications

\- \*\*Node Exporter\*\* — exposes host system metrics

\- \*\*Docker / Docker Compose\*\* — runs Prometheus + Grafana on the monitoring server

\- \*\*AWS EC2\*\* — compute for both servers (t2.micro, Amazon Linux 2023)

\- \*\*AWS CloudWatch + SNS\*\* — independent

