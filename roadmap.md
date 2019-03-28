# Roadmap

## 0.1 Basics
The first version will support only a single AWS account. It will periodically fetch all reservations and instances associated with a given account and generate a report about any underutilized reservations or on-demand instances not covered by any reservation.


## 0.2 Web API and view
Next version will bring rest API to interact with the software and a simple web app to watch generated reports.


## 0.3 Multi-account support
Many bigger organizations use multiple accounts to organize their EC2 instances and reservations. This version will support many multi-account scenarios and will add account awareness to the report. E.g., sometimes unused reservation associated with the given account may be easily moved to a different account to cover some on-demand instances there.


## 0.4 Convertible reservations
Convertible reservations are a great way to lower EC2 bills, but it can be hard to spot some potential savings. This version will bring conversion hints to the report and by EC2 pricing will suggest reservation conversions.


## 0.5 Alerting
It's way too easy to forget about checking the reservation report page, so this version will bring basic support for alerting through email and slack. Users will be alerted about any unused reservations, running on-demand instances and new conversion hints.


## 0.6 Advanced alerting
Too many alerts and hints can quickly overwhelm users, so this version will improve this functionality with alerts/hints prioritization, grouping, ability to ignore some kinds of alerts/hints, and configuration options (e.g., working hours, email digests, etc)
Introducing a possibility to perform suggested action with a simple click will make the user's life even more comfortable.


## 0.7 Dynamic environments
With auto-scaling groups, development environments or periodical tasks spawning new instances it can be tricky to create an optimal reservation strategy. This version will introduce reservation utilization over time to better support such scenarios.

## 0.8 Reservation splitting
Better hinting by suggesting splitting reservations into smaller chunks and convert or sell them. Performing a series of actions (split, convert one chunk, convert another chunk, sell the rest...) can be daunting. This version will also add an ability to easily (one-click) perform a series of such actions.

## 1.0 Polish
Polished, easy to deploy and maintain software ready to use.
