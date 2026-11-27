# Tamil Calendar 2027 data: festivals and monthly days

Dates of Tamil festivals and monthly observance days (Amavasai, Pournami, Pradosham, Ekadasi, Sashti,
Karthigai, Sankatahara Chathurthi) for 2027, plus December 2026, as JSON, CSV and iCalendar (ICS).

This is the data behind [tamilcalendarsheet.com](https://tamilcalendarsheet.com), published so apps, bots and calendars can use it
without scraping. Every date links to that day's full panchangam on the site.

| Data set | Events | Files | Live subscription URL |
|---|---|---|---|
| Tamil Festivals 2027 | 36 | [JSON](2027/tamil-festivals-2027.json) · [CSV](2027/tamil-festivals-2027.csv) · [ICS](2027/tamil-festivals-2027.ics) | https://tamilcalendarsheet.com/2027/tamil-festivals-2027.ics |
| Tamil Monthly Days 2027 | 121 | [JSON](2027/tamil-monthly-days-2027.json) · [CSV](2027/tamil-monthly-days-2027.csv) · [ICS](2027/tamil-monthly-days-2027.ics) | https://tamilcalendarsheet.com/2027/tamil-monthly-days-2027.ics |

## Add to Google Calendar, iPhone or Outlook

Don't download the ICS to subscribe: use the live subscription on
[https://tamilcalendarsheet.com/2027/add-to-calendar](https://tamilcalendarsheet.com/2027/add-to-calendar). It updates itself if a date is ever corrected.

## How the dates are worked out

- **Place**: Chennai (13.0827°N, 80.2707°E), Indian Standard Time. Most dates are the same across
  Tamil Nadu; a few that depend on sunrise or moonrise can differ by a day elsewhere.
- **Tamil months**: the Sun's entry into each sidereal sign, Lahiri ayanamsa. If the Sun enters a sign after
  sunset, the month starts the next day.
- **Tithi, nakshatram**: taken at sunrise unless the rule says otherwise. Each row's `rule` field gives the rule
  for that date, e.g. "Thai 1, the day the Sun enters Makara".
- **Checked against** Drik Panchang (Chennai) festival and vrat lists before publishing.
  Full explanation: [How the Tamil calendar is calculated](https://tamilcalendarsheet.com/how-tamil-calendar-is-calculated).

## Fields (JSON `events` and CSV columns)

| Field | Example | Meaning |
|---|---|---|
| `date` | 2027-01-15 | Gregorian date (ISO 8601) |
| `weekday` | Friday | |
| `id` | thai-pongal | Stable id of the festival or observance |
| `kind` | festival | `festival`, `amavasai`, `pournami`, `pradosham`, `ekadasi`, `sashti`, `karthigai` or `sankatahara` |
| `name_en`, `name_ta` | Thai Pongal, தைப் பொங்கல் | Name in English and Tamil |
| `tamil_month`, `tamil_month_ta`, `tamil_day` | Thai, தை, 1 | Tamil (solar) date |
| `rule` | Thai 1, the day the Sun enters Makara | How the date is fixed |
| `url` | https://tamilcalendarsheet.com/2027/january/15 | Daily sheet with timings |

CSV files are UTF-8 with a header row. ICS events are all-day, with stable UIDs.

## License and credit

[CC BY 4.0](LICENSE). Use it freely, including in commercial apps; credit with a link to
[tamilcalendarsheet.com](https://tamilcalendarsheet.com).

Found a wrong date? Open an issue with a reference (a panchangam or temple notice) and the date you expect.
