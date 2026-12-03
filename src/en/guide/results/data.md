---
layout: TableLayout-2-25_75
title: Exported Data
tags:
  - Results
  - Dashboards
  - Indicators
  - Reports
  - Events
  - Export
---

# Exported Data

::: tip Data by numerical order or by action objective
In exported data, we show both the objective and the numerical order of the action. For example, data_unique.1 may be equal to data_unique.training when the first step of the campaign is of type training.
:::

When exporting data from the platform via reports or integrating with the API, the data will be exported according to the definitions below. [API](../companies/api)

Our API is documented at: [API Documentation](http://apidocs.phishx.io)

::: details Want a new ready-made, customized report?
Talk to the Customer Success team. [Customer Success](mailto:cs@phishx.io)
:::

## About actions

Each new step (or action) reached by the user is recorded.
There is no single fixed order on the platform; actions follow the order defined in your campaign.
By governance and compliance definitions, a user only moves to a new action when they actually interact with the campaign, such as by clicking buttons or submitting information.

To view details of the main actions: [Actions](actions)

## Total vs. Unique

| Type                                               | Description                                                                                                                                                   |
| :------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| <b>Total</b> <br> <small>(data.X)</small>          | Useful for knowing how many times a person performed that action. Total calculation. Ideal for analyzing distribution lists or multiple accesses per contact. |
| <b>Unique</b> <br> <small>(data_unique.X)</small> | Useful for knowing whether the person performed the action or not. Unique calculation. Ideal for counting the number of people. This is the platform default. |

## Order of Main Actions

| Actions                                                                                         | Totals                     | Unique                                   |
| :---------------------------------------------------------------------------------------------- | :------------------------- | :--------------------------------------- |
| <b>Sent</b>                                                                                     | data.sent                  | data_unique.sent                         |
| <b>Open</b> <br> <small>(Traditional)</small>                                                   | data.open_mail             | data_unique.open_mail                    |
| <b>Click</b> <br> <small>(Conversion or Main Activity)</small>                                  | data.1                     | data_unique.1                            |
| <b>Interaction</b> <br> <small>(Open or Click)</small>                                          | data.open_mail <br> data.1 | data_unique.open_mail <br> data_unique.1 |
| <b>Second Activity</b> <br> <small>(Completed Main Activity)</small>                            | data.2                     | data_unique.2                            |
| <b>Other Activities</b> <br> <small>(...)</small>                                               | data.X                     | data_unique.X                            |
| <b>Completed All Activities</b> <br> <small>(and was redirected to the default website)</small> | data.last                  | data_unique.last                         |

## Main Metrics

| Metric                                                         | Description                                                                                                                                                                                                       |
| :------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <b>Interactions</b> <br> <small>(Opens / Sent)</small>         | Secondary metric to measure the target audience's interest/read rate for the topic.                                                                                                                               |
| <b>Conversions</b> <br> <small>(Clicks / Opens)</small>        | Primary metric to measure the target audience's conversion/click rate for the topic.                                                                                                                              |
| <b>Completions</b> <br> <small>(Completed / Main Step)</small> | Optional metric to measure the target audience's completion rate for the main activity. The main activity can vary by campaign. Examples: Completing the Training, Answering the Quiz, Accepting the Policy, etc. |

## Main Action Objectives

| Objectives            | Totals              | Unique                     |
| :-------------------- | :------------------ | :------------------------- |
| <b>Training</b>       | data.training       | data_unique.training       |
| <b>Closure</b>        | data.closure        | data_unique.closure        |
| <b>Web Simulation</b> | data.web_simulation | data_unique.web_simulation |
| <b>Quiz</b>           | data.quiz           | data_unique.quiz           |
| <b>Documentation</b>  | data.documentation  | data_unique.documentation  |
| <b>Policy</b>         | data.policy         | data_unique.policy         |
| <b>Redirection</b>    | data.redirection    | data_unique.redirection    |

## Main Campaign Template Examples

### Message -> Open -> Redirection

| Start              | End  | Totals                       | Unique                                     |
| :----------------- | :--- | :--------------------------- | :----------------------------------------- |
| <b>Sent</b>        |      | data.sent                    | data_unique.sent                           |
| <b>Open</b>        | Sent | data.interaction             | data_unique.interaction                    |
| <b>Redirection</b> |      | data.1 <br> data.redirection | data_unique.1 <br> data_unique.redirection |

### Message -> Open -> Training -> Feedback

| Start           | End      | Totals                    | Unique                                  |
| :-------------- | :------- | :------------------------ | :-------------------------------------- |
| <b>Sent</b>     |          | data.sent                 | data_unique.sent                        |
| <b>Open</b>     | Sent     | data.interaction          | data_unique.interaction                 |
| <b>Training</b> | Open     | data.1 <br> data.training | data_unique.1 <br> data_unique.training |
| <b>Feedback</b> | Training | data.2 <br> data.closure  | data_unique.2 <br> data_unique.closure  |
| <b>Last</b>     | Feedback | data.last                 | data_unique.last                        |

### Message -> Open -> Web Simulation -> Training -> Feedback

| Start                 | End            | Totals                          | Unique                                        |
| :-------------------- | :------------- | :------------------------------ | :-------------------------------------------- |
| <b>Sent</b>           |                | data.sent                       | data_unique.sent                              |
| <b>Open</b>           | Sent           | data.interaction                | data_unique.interaction                       |
| <b>Web Simulation</b> | Open           | data.1 <br> data.web_simulation | data_unique.1 <br> data_unique.web_simulation |
| <b>Training</b>       | Web Simulation | data.2 <br> data.training       | data_unique.2 <br> data_unique.training       |
| <b>Feedback</b>       | Training       | data.3 <br> data.closure        | data_unique.3 <br> data_unique.closure        |
| <b>Last</b>           | Feedback       | data.last                       | data_unique.last                              |
