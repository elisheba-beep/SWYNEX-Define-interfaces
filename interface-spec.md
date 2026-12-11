# Virtual Sensor Interface Specification

**Project:** Simulated sensor monitor (Swynex Embedded Systems Internship, Task 01: Define interfaces)
**Data:** Synthetic practice data (`practice-data.csv`, 24 records, 6 fields). It is fictional and not from a real system.

## Field table

| Field | Type | Unit / format | Allowed values / range | Required? | Notes |
|---|---|---|---|---|---|
| sample_id | text | `SAMPLE-` + 4 digits | `SAMPLE-0001` to `SAMPLE-9999`, unique | Yes | Keep as text so leading zeros are not lost |
| timestamp | date-time | ISO 8601, UTC: `YYYY-MM-DDTHH:MM:SSZ` | Must be a real calendar date and time | Yes | `Z` means UTC. A date that does not exist (e.g. `2026-02-30T08:00:00Z`) is rejected |
| sensor | text | n/a | `voltage`, `current`, `temperature` (lowercase, exact match) | Yes | Any other value is rejected |
| value | integer | V / mA / °C, depending on `sensor` | voltage: 0 to 100 V; current: 0 to 100 mA; temperature: -40 to 125 °C | Yes | Engineering units after ADC scaling. Raw ADC counts are not part of this interface |
| threshold | integer | Same unit as `value` | Same range as `value` for that sensor | Yes | A threshold outside its sensor's range is rejected |
| status | text | n/a | `open`, `pending`, `closed` (lowercase, exact match) | Yes | Set by the monitoring system, not derived from value vs. threshold (e.g. SAMPLE-0016 and SAMPLE-0022 are `pending` while below threshold) |

## Sensor units and ranges

| Sensor | Unit | Range | What it measures | Reasoning |
|---|---|---|---|---|
| voltage | V (DC) | 0 to 100 V | A monitored DC power rail (not a microcontroller pin) | A resistor divider scales 0 to 100 V down to 0 to 3.3 V for the microcontroller's ADC. The 87 V maximum in the practice data is realistic for a monitored rail |
| current | mA | 0 to 100 mA | Load current on a small embedded circuit | 72 A would be unrealistic for a small embedded monitor, while 72 mA is typical. The 72 mA maximum in the data sits at 72% of full scale, leaving headroom for transient spikes |
| temperature | °C | -40 to 125 °C | Hot spot on a power component (e.g. MOSFET or voltage regulator) | Standard industrial temperature-sensor range. The 92 °C maximum in the data is within range and would justify a thermal warning |

## General rules

- Every field is required. A missing or empty field makes the record invalid; missing values are never filled in automatically.
- `value` and `threshold` must be whole numbers. Decimals are rejected.
- Invalid records are rejected with a clear reason. They are never silently corrected.
