---
title: Access control by hours
tags:
  - Companies
  - Settings
---

# Access control by hours

::: tip Multiple time zones
Each country or region has several time zones.<br>
We recommend enabling global hours based on the earliest and latest hours in your region to support all your users.<br>
If you need additional support, contact [Customer Success](mailto:cs@phishx.io).
:::

Manage access availability to PhishX content and knowledge portals based on access hours.

1. In **Security** -> **Access Control by Hours**:

   In **Enabled**, define whether the module will be enabled.

   In **Global**, define whether only the global setting will be active.

   In **Days**, define the specific days.

   In **Hours**, define the specific hours. Global hours are based on global **UTC** time.

   ![Access Control by Hours](https://cdn.phishx.io/phishx-docs/images/phishx_companies_hours_01.webp)

2. Optionally add specific settings per time zone.

   Add a new one. Click **+**.

   In **Time Zone**, define the new time zone.

   In **Days**, define the specific days.

   In **Hours**, define the specific hours. Time zone hours are based on the **time zone** local time.

   ::: details Time zone control
   If the global enabled option is unchecked, and there is a specific policy for the time zone, it overrides the global policy.<br>
   The time zone can be identified by the user's public access (source IP), when available.
   :::
