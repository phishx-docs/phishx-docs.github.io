---
layout: TableLayout-3-33_33_34
title: Communications
tags:
  - Requirements
---

# Communications

::: tip Tip
All PhishX Web servers use SSL certificates.
:::

## Campaigns (**Messages**)

<br>

| SOURCE           | DESTINATION        |     SERVICE     |
| :--------------- | :----------------- | :-------------: |
| PHISHX PROVIDERS | USERS              |        -        |
| USERS            | PHISHX WEB SERVERS | 443/TCP (HTTPS) |

## Administrative Portal (**PhishX**)

<br>

| SOURCE               | DESTINATION        |     SERVICE     |
| :------------------- | :----------------- | :-------------: |
| ADMINISTRATIVE USERS | PHISHX WEB SERVERS | 443/TCP (HTTPS) |

## Users Portal (**My PhishX**)

<br>

| SOURCE | DESTINATION        |     SERVICE     |
| :----- | :----------------- | :-------------: |
| USERS  | PHISHX WEB SERVERS | 443/TCP (HTTPS) |
