\# Skyhigh Portfolio Project 5 — Production Monitoring with Prometheus + Grafana



\## Project description



A production-style monitoring stack deployed on AWS to give a team real-time visibility into infrastructure health. Before this project, the team had no dashboards and no alerts — problems were discovered only when customers complained. This stack scrapes system metrics every 15 seconds, visualizes them on live dashboards, and fires alerts before issues become outages, with an independent AWS-level safety net



\## Architecture

┌─────────────────────────┐ ┌──────────────────────────┐

│ skyhigh-target (EC2) │ │ skyhigh-monitor (EC2) │

│ │ │ │

│ Node Exporter :9100 ◄─┼─────────┼── Prometheus :9090 │

│ (system metrics) │ scrape │ (scrapes every 15s) │

│ │ every │ │ │

└─────────────────────────┘ 15s │ ▼ │

│ Grafana :3000 │

│ (dashboards + alerts) │

└──────────────┬─────────────┘

│ alert fires

▼

Webhook (webhook.site)



&#x20;                         ┌──────────────────────────┐

&#x20;                         │  AWS CloudWatch           │

&#x20;                         │  watches monitor's own    │

&#x20;                         │  CPU independently        │

&#x20;                         └──────────────┬─────────────┘

&#x20;                                        │ alarm fires

&#x20;                                        ▼

&#x20;                                  SNS → Email



Prometheus pulls metrics from Node Exporter on the target server over the private VPC network. Grafana visualizes what Prometheus collects and evaluates alert rules against it. A separate CloudWatch alarm watches the monitoring server's own CPU — an independent layer that still works even if the Prometheus/Grafana stack itself goes down.



\## Tech stack



\- \*\*Prometheus\*\* — metrics collection and alert evaluation

\- \*\*Grafana\*\* — dashboards and alert notifications

\- \*\*Node Exporter\*\* — exposes host system metrics

\- \*\*Docker / Docker Compose\*\* — runs Prometheus + Grafana on the monitoring server

\- \*\*AWS EC2\*\* — compute for both servers (t2.micro, Amazon Linux 2023)

\- \*\*AWS CloudWatch + SNS\*\* — independent alarm on the monitoring server's own health



\## How to deploy



1\. \*\*Launch 2 EC2 instances\*\* (t2.micro, Amazon Linux 2023) in the same VPC/security group — `skyhigh-monitor` and `skyhigh-target`. Open inbound ports: 22 (SSH, your IP), 3000 (Grafana, your IP), 9090 (Prometheus, your IP), 9100 (Node Exporter, from the security group itself).



2\. \*\*On the target server\*\*, install and run Node Exporter:

```bash

&#x20;  sudo yum install -y wget

&#x20;  wget https://github.com/prometheus/node\_exporter/releases/download/v1.7.0/node\_exporter-1.7.0.linux-amd64.tar.gz

&#x20;  tar xvfz node\_exporter-1.7.0.linux-amd64.tar.gz

&#x20;  cd node\_exporter-1.7.0.linux-amd64

&#x20;  nohup ./node\_exporter \&

```



3\. \*\*On the monitor server\*\*, install Docker + Docker Compose:

```bash

&#x20;  sudo yum install -y docker

&#x20;  sudo systemctl start docker

&#x20;  sudo systemctl enable docker

&#x20;  sudo usermod -aG docker ec2-user

&#x20;  sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

&#x20;  sudo chmod +x /usr/local/bin/docker-compose

```



4\. \*\*Copy `docker-compose.yml` and `prometheus.yml`\*\* from this repo onto the monitor server (update the target's private IP in `prometheus.yml` to match your own), then:

```bash

&#x20;  docker-compose up -d

```



5\. \*\*Verify Prometheus is scraping successfully\*\* at `http://<monitor-public-ip>:9090/targets`.



6\. \*\*Log into Grafana\*\* at `http://<monitor-public-ip>:3000`, add Prometheus as a data source (`http://prometheus:9090`), and import dashboard ID `1860` ("Node Exporter Full") — or import `dashboard.json` from this repo directly.



7\. \*\*Set up alerts\*\* in Grafana (CPU > 80% for 2 min, disk > 90%) with a contact point of your choice, and a CloudWatch alarm on the monitor's own CPU (> 90% for 5 min) with an SNS email subscription.



\## Screenshots



\*\*Prometheus target healthy:\*\*

!\[Prometheus targets](screenshots/prometheus-targets-up.png)



\*\*Grafana dashboard with live metrics:\*\*

!\[Grafana dashboard](screenshots/grafana-dashboard.png)



\*\*Grafana alert firing:\*\*

!\[Alert firing](screenshots/alert-firing.png)



\*\*CloudWatch alarm email:\*\*

!\[CloudWatch email](screenshots/cloudwatch-email.png)



\## Runbook



\### Alert: High CPU Usage (Grafana, CPU > 80% for 2 min)

\*\*What to check:\*\*

\- SSH into the target server and run `top` to identify which process is consuming CPU.

\- Check if this coincides with a recent deployment or scheduled job.

\- If it's a legitimate traffic spike, consider whether the instance needs to be scaled up.

\- If it's a runaway process, investigate and restart the affected service.



\### Alert: High Disk Usage (Grafana, disk > 90%)

\*\*What to check:\*\*

\- SSH into the affected server and run `df -h` to see which mount is full.

\- Run `du -sh /\* | sort -rh | head` to find the largest directories.

\- Check log files and temp directories for uncontrolled growth — this project's own scenario (the database server had silently filled its disk before) is a reminder that log rotation and cleanup jobs matter.

\- Clear or archive old files, or attach additional storage if the growth is legitimate.



\### Alarm: Monitoring Server High CPU (CloudWatch, > 90% for 5 min)

\*\*What to check:\*\*

\- This alarm watches the monitoring server itself — if it fires, the observability stack's health is in question, not just the app being monitored.

\- SSH into `skyhigh-monitor` and check `docker stats` to see if Prometheus or Grafana is consuming unusual CPU.

\- Check if Prometheus's storage/retention settings are causing excessive compaction work.

\- If the monitor server is genuinely overloaded, consider moving to a larger instance type.



\## Cost note and teardown



Two t2.micro EC2 instances cost roughly $1 if run for a few days (Free Tier eligible for the first year; \~$0.012/hour each afterward). To avoid ongoing charges:



1\. Terminate both EC2 instances (EC2 Console → select both → Instance state → Terminate)

2\. Delete the CloudWatch alarm (`skyhigh-monitor-high-cpu`)

3\. Optionally delete the SNS topic (`skyhigh-monitor-alerts`)

