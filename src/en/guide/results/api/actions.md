---
layout: TableLayout-2-25_75
title: Example and Actions
tags:
  - Results
  - Dashboards
  - Indicators
  - Reports
  - Events
  - Export
  - API
---

# Example and Actions

## Report report_simple_1

### Sample Response

The set of fields may vary depending on the API call parameters.

| Field                      | Description                 |
| :------------------------- | :-------------------------- |
| action                     | Translated action.          |
| action_group               | Fixed action.               |
| campaign_category          | Campaign Category.          |
| campaign_date              | Campaign Day.               |
| campaign_date_year         | Campaign Year.              |
| campaign_date_year_month   | Campaign Year and Month.    |
| campaign_date_year_quarter | Campaign Year and Quarter.  |
| campaign_id                | Campaign ID.                |
| campaign_objective         | Campaign Objective.         |
| date (America/Sao_Paulo)   | Action date with time zone. |
| domain                     | Contact domain.             |
| email                      | Contact email.              |
| qty                        | Number of actions.          |
| subdomain                  | Organization subdomain.     |
| user                       | Other contact attributes.   |

```json
[
  {
    "action": "mensagem aberta",
    "action_group": "message_opened",
    "campaign_category": "official",
    "campaign_date": "2025-06-02",
    "campaign_date_year": "2025",
    "campaign_date_year_month": "2025-06",
    "campaign_date_year_quarter": "2025-Q2",
    "campaign_id": 7425,
    "campaign_name": "Teste Google",
    "campaign_objective": "simulation",
    "date (America/Sao_Paulo)": "2025-06-04 09:27:03",
    "domain": "vieira.net",
    "email": "pedro@vieira.net",
    "qty": 1,
    "subdomain": "phishx",
    "user": {
      "domain": "vieira.net",
      "subdomain": "phishx"
    }
  }
]
```

### Actions (action_group)

Actions not yet performed are virtual and temporary; up to the present moment they have not been carried out.
Some actions may be optional or recorded at the same timestamp. Example: If there was no open before the click, both the click and the open are recorded at the same time.

| Action                      | Description             |
| :-------------------------- | :---------------------- |
| message_delivered           | Message delivered.      |
| message_opened              | Message opened.         |
| message_clicked             | Message clicked.        |
| message_websimulation_start | Data page accessed.     |
| message_websimulation       | Data captured.          |
| message_training_start      | Training started.       |
| message_training            | Training completed.     |
| message_reported            | Message reported.       |
| message_replied             | Message replied.        |
| no_message_opened           | Message not opened.     |
| no_message_clicked          | Message not clicked.    |
| no_message_websimulation    | Data not captured.      |
| no_message_training         | Training not completed. |
| no_message_reported         | Message not reported.   |
| no_message_replied          | Message not replied.    |

## Report report_details_1

### Sample Response

The set of fields may vary depending on the API call parameters.

| Field                    | Description                 |
| :----------------------- | :-------------------------- |
| action                   | Original action.            |
| action_group             | Action Group.               |
| campaign_id              | Campaign ID.                |
| campaign_name            | Campaign Name.              |
| campaign_category        | Campaign Category.          |
| campaign_objective       | Campaign Objective.         |
| date (America/Sao_Paulo) | Action date with time zone. |
| ip                       | Access IP.                  |
| isp                      | Access ISP.                 |
| email                    | Contact email.              |
| ua                       | Access user-agent.          |
| user                     | Other contact attributes.   |

```json
[
  {
    "action": "sent",
    "action_group": "sent",
    "campaign_category": "official",
    "campaign_id": 8439,
    "campaign_name": "Teste 20260810",
    "campaign_objective": "simulation",
    "campaign_type": "email",
    "date (America/Sao_Paulo)": "2026-08-10 17:45:15.000000",
    "ip": null,
    "isp": null,
    "email": "pedro.vieira@phishx.io",
    "ua": null
  },
  {
    "action": "1",
    "action_group": "training",
    "campaign_category": "official",
    "campaign_id": 8439,
    "campaign_name": "Teste 20260810",
    "campaign_objective": "simulation",
    "campaign_type": "email",
    "date (America/Sao_Paulo)": "2026-08-10 17:46:18.000000",
    "ip": "152.245.91.71",
    "isp": "Vivo",
    "email": "pedro.vieira@phishx.io",
    "ua": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/151.0.0.0 Safari/537.36 Edg/151.0.0.0"
  }
]
```

### Actions (action_group)

Actions not yet performed are virtual and temporary; up to the present moment they have not been carried out.
Some actions may be optional or recorded at the same timestamp. Example: If there was no open before the click, both the click and the open are recorded at the same time.

| Action                         | Description                                                                                                                                                                                                                                        |
| :----------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| sent (Sent)                    | When the platform actually sent the message. It will only appear in the Events, Reports, and API modules.                                                                                                                                          |
| open_mail (Open)               | When the person loads external content in messages, especially images. This can be automatic or manual depending on the settings of each device and application.                                                                                   |
| open_attachment (Attachment)   | When the person opens the attachment in special campaigns that send an attached file with the message.                                                                                                                                             |
| 1 (Click)                      | When the person clicks any link in the message.                                                                                                                                                                                                    |
| training (Training)            | When the person reaches the Training step according to the campaign configuration. For all purposes, they viewed and read the template, without necessarily moving to the next step.                                                               |
| closure (Closure)              | When the person reaches the Closure step according to the campaign configuration. For all purposes, they viewed and read the template, without necessarily moving to the next step.                                                                |
| quiz (Quiz)                    | When the person reaches the Quiz step according to the campaign configuration. For all purposes, they viewed and read the template, without necessarily moving to the next step.                                                                   |
| websimulation (Web Simulation) | When the person reaches the Web Simulation step according to the campaign configuration. For all purposes, they viewed and read the template, without necessarily moving to the next step.                                                         |
| documentation (Document)       | When the person reaches the Documents step according to the campaign configuration. For all purposes, they viewed and read the template, without necessarily moving to the next step.                                                              |
| redirection (Redirection)      | When the person is redirected to another destination according to the campaign configuration.                                                                                                                                                      |
| other (Other)                  | When the person reaches the Other step according to the campaign configuration. For all purposes, they viewed and read the template, without necessarily moving to the next step.                                                                  |
| data (Data)                    | When the person submits any information, such as a rating, comment, quiz, or formal acknowledgment of a document. This action is always linked to another step, for example step 2 (Closure). In this example, it will be recorded as Step 2 Data. |
| last (Last)                    | When the person gives the final acknowledgment in the last action. This is a dynamic and automatic action that records the "completion" of all actions. In your case, when the person clicked "Finish" or gave their feedback in the closure step. |
| report (Report)                | When the person uses our applications available on Google and Microsoft platforms to report a suspicious message, forwarding it to your team for analysis. Not applicable in your case.                                                            |
