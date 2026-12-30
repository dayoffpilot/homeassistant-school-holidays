# Public and school holidays for Home Assistant

Two calendars for the place you live in: **public holidays** and **school holidays**, for 37 countries and their regions. School holidays cover 17 of them, from the ministries' own calendars.

A calendar is `on` while a holiday is going on, so it works in automations as it is.

## Install

1. In HACS, add this repository as a custom repository of the type Integration, then download **Day Off Pilot**.
2. Restart Home Assistant.
3. Open Settings, Devices & services, Add integration, and choose **Day Off Pilot**.
4. Choose your country and region. Add the integration again for a second place.

## Example: no school alarm in the holidays

```yaml
conditions:
  - condition: state
    entity_id: calendar.bavaria_school_holidays
    state: "off"
```

The name of your calendar follows your place and the language of your system: look it up under Settings, Devices & services.

Weekends are not holidays, so add a weekday condition for "is there school today".

## Good to know

- Breaks that a ministry has not published yet are missing from the calendar until it does.
- The data of your country is fetched from `dayoffpilot.com` once a day. The request contains only the country code.
- The code is MIT. The data is by [Day Off Pilot](https://dayoffpilot.com/data/), CC BY-SA 4.0, and builds on the open-source date-holidays project.

Found a wrong date? Write to contact@dayoffpilot.com.
