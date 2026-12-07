# Infrastructure Monitoring Platform

A monitoring and alerting stack built with Prometheus, Grafana and Alertmanager, run as containers with Docker Compose. It watches the health of a server, checks that a network gateway and websites are reachable, and sends an email and a Slack message when something fails.

## The problem

Teams that run servers, networks and client websites often find out about a failure only when a user complains. This project watches the systems continuously, shows their state on dashboards, and alerts the right people within minutes of a fault, so problems can be fixed before users notice.

## Architecture

![Architecture diagram](docs/architecture.svg)

| Component | Port | Role |
| --- | --- | --- |
| Prometheus | 9090 | Collects metrics every 15 seconds, stores them, and evaluates the alert rules |
| Node Exporter | 9100 | Exposes host metrics: CPU, memory and disk |
| Blackbox Exporter | 9115 | Probes targets from outside: ICMP (ping), HTTP and TCP |
| Alertmanager | 9093 | Groups alerts, removes duplicates, and sends notifications |
| Grafana | 3000 | Dashboards that read from Prometheus |

## What is monitored and when it alerts

Each alert has a warning or critical level. The duration is how long the condition must hold before the alert fires, which avoids alerts from short spikes.

| Alert | Condition | Level | Fires after |
| --- | --- | --- | --- |
| HighCPUUsageWarning | CPU usage above 70% | Warning | 7 minutes |
| HighCPUUsageCritical | CPU usage above 79% | Critical | 7 minutes |
| HighMemoryUsageWarning | Memory usage above 70% | Warning | 7 minutes |
| HighMemoryUsageCritical | Memory usage above 79% | Critical | 7 minutes |
| HighDiskUsageWarning | Disk usage above 70% | Warning | 10 minutes |
| HighDiskUsageCritical | Disk usage above 80% | Critical | 7 minutes |
| WifiDown | Gateway does not answer ping | Critical | 10 minutes |
| ClientSiteDown | Website does not answer over HTTP | Critical | 20 minutes |
| ServiceTCPProbeFailed | TCP port does not accept connections | Critical | 10 minutes |

Notifications are grouped by alert name and severity, repeated every 3 hours while a fault continues, and a "resolved" message is sent when it clears. Alerts go to email (formatted HTML) and to a Slack channel.

## Screenshots

**Prometheus targets.** Every scrape job reports UP: the host metrics, the ping checks, the website check and the TCP check.

![Prometheus targets](docs/screenshots/prometheus-targets.png)

**Alert rules.** The rules are grouped by system, network and client alerts, and the page shows which ones are firing.

![Prometheus alert rules](docs/screenshots/prometheus-alerts.png)

**Alertmanager.** Firing alerts arrive grouped by alert name and severity, as set in the routing rules.

![Alertmanager alert groups](docs/screenshots/alertmanager-alert.png)

**Notification received.** Alertmanager emailed the alerts within minutes of them firing.

![Alert notification on a phone](docs/screenshots/alert-notification.png)

## How to run it

You need Docker and Docker Compose.

1. Download or clone this repository.
2. Open `alertmanager/alertmanager.yml` and replace the values in capitals: the Gmail address, a Gmail app password, the recipient address, and the Slack webhook address. If you do not use Slack, delete the `slack_configs` block.
3. Open `prometheus/prometheus.yml` and replace the example gateway address (`192.168.1.1`) and website (`https://example.com`) with the targets you want to watch.
4. Start the stack:

   ```bash
   docker compose up -d
   ```

5. Open the services in a browser:
   - Prometheus: http://localhost:9090 (check Status, then Targets)
   - Alertmanager: http://localhost:9093
   - Grafana: http://localhost:3000 (the first login is `admin` and `admin`; change the password when asked)
6. In Grafana, go to Connections, then Data sources, then Add data source, choose Prometheus, enter `http://prometheus:9090`, and select Save and test. Then build or import a dashboard.

### Test the alert path

This sends a test alert straight to Alertmanager, so you can confirm that email and Slack work without waiting for a real fault:

```bash
curl -X POST -H "Content-Type: application/json" http://localhost:9093/api/v2/alerts \
  -d '[{"labels":{"alertname":"TestAlert","severity":"warning","instance":"test"},"annotations":{"summary":"Test alert","description":"Manual test of the notification path."}}]'
```

## Repository layout

```
docker-compose.yml          the five services and their network
prometheus/prometheus.yml   what to scrape and how often
prometheus/rules/           alert rules
alertmanager/               routing and notification settings
blackbox/blackbox.yml       probe types: ICMP, HTTP, TCP
docs/                       architecture diagram and screenshots
```

## Security notes

- Real passwords and webhook addresses are never stored in this repository. The configuration uses placeholders, and `.gitignore` blocks common secret files.
- If you publish your own copy, check every file for credentials first.

## Possible improvements

- Pin the container image versions instead of using the latest tag.
- Add an alert for any monitored target that stops responding.
- Store the Grafana dashboards as files so they are created automatically.
- Move credentials into environment variables or Docker secrets.
- Serve the web interfaces over HTTPS with authentication.
