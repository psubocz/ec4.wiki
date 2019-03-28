# Architecture overview

![Architecture overview](images/architecture_overview.png)

## Analytics + db
The main component performing an analysis of reservation usage and suggesting actions.
Stores results and any intermediate data that could be helpful in next runs.

## AWS integration
As name implies a component responsible for communication with AWS.

## EC2 usage analyser + timeseries db
Polls for current instances list and stores reservation utilization as a time serie.

## Web API
Provides simple API to fetch reports/hints/alerts and perform any tasks initiated by user.

## Web view
Allows for easy viewing of reports/hints/alerts.

## Alerting subsystem + db/queue
Manages all alerts/hints/reports produced by analytics module

### Slack integration
Sends alerts/hints to slack

### Email integration
Sends alerts/hints/reports to a configured email(s)
