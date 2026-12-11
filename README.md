# Task 01: Define Interfaces (Virtual Sensor Interface Spec)

Swynex Embedded Systems Internship, Curriculum V2, simulated sensor monitor project.

**Goal:** specify the interface for a virtual sensor reading (fields, types, units, allowed ranges), then check the supplied practice data against it.

> All data in this submission is **synthetic practice data** supplied by Swynex or created for testing. It contains no real records, credentials or personal information.

## Folder contents

```
SWYNEX-Define-interfaces/
├── README.md                  This report
├── interface-spec.md          Main deliverable: the interface spec
├── checker.py                 Script that checks records against the spec
├── inputs/
│   ├── practice-data.csv      Original supplied input (unchanged)
│   ├── data-dictionary.csv    Original supplied field list (unchanged)
│   ├── synthetic-test-missing.csv  Synthetic test input for T02 (created by me)
│   └── synthetic-test-invalid.csv  Synthetic test input for T03 (created by me)
└── outputs/
    ├── test-log.txt           Checker output from all three test runs
    ├── test-run.png           Screenshot of the test log
    └── validation-template.csv  Completed validation table (T01 to T03)
```

## Tools and setup

- macOS, zsh terminal
- Python 3.9.6, standard library only (`csv`, `re`, `datetime`, `sys`). Nothing needs to be installed.

## How to reproduce

From the `SWYNEX-Define-interfaces` folder:

```
python3 checker.py inputs/practice-data.csv > outputs/test-log.txt
python3 checker.py inputs/synthetic-test-missing.csv >> outputs/test-log.txt
python3 checker.py inputs/synthetic-test-invalid.csv >> outputs/test-log.txt
cat outputs/test-log.txt
```

The checker prints `VALID` or `REJECTED` (with the reason) for each record, then a summary line.

## Original-to-output workflow

1. **Read the inputs.** I reviewed `practice-data.csv` (24 records, 6 fields) and `data-dictionary.csv`. The dictionary gives no units, so I chose them (see Assumptions).
2. **Write the spec.** From the data, I defined each field's type, unit, allowed values and range in `interface-spec.md`.
3. **Turn the spec into checks.** `checker.py` encodes each rule from the spec (required fields, ID format, timestamp format, allowed sensors and statuses, whole numbers, per-sensor ranges).
4. **Create synthetic test inputs.** `synthetic-test-missing.csv` has an empty `value`, and `synthetic-test-invalid.csv` has an out-of-range temperature.
5. **Run and record.** I ran the checker on all three inputs and saved the output to `outputs/test-log.txt`, then recorded expected and observed results in `outputs/validation-template.csv`.

No original input file was modified, and no missing values were filled in.

## Assumptions

| Sensor | Unit | Range | Reasoning |
|---|---|---|---|
| voltage | V (DC) | 0 to 100 V | Measures a monitored DC power rail, not a microcontroller pin. A resistor divider scales 0 to 100 V down to 0 to 3.3 V for the microcontroller's ADC (3.3 V logic, e.g. ESP32 or STM32). The data's maximum of 87 V is realistic for such a rail. |
| current | mA | 0 to 100 mA | 72 A would be unrealistic for a small embedded monitor, while 72 mA is typical. The data's maximum of 72 mA sits at 72% of full scale, leaving headroom for transient spikes. |
| temperature | °C | -40 to 125 °C | Measures a hot spot on a power component (e.g. MOSFET or voltage regulator). This is the standard industrial temperature-sensor range. The data's maximum of 92 °C would justify a thermal warning. |

Other assumptions:
- `value` and `threshold` are in engineering units after ADC scaling. Raw ADC counts are not part of this interface.
- `value` and `threshold` are whole numbers, as in all the practice data.
- `sensor` and `status` values are lowercase and must match exactly.
- Every field is required. Records with missing fields are rejected, not repaired.

## Validation summary

| Test | Input | Expected | Observed | Result |
|---|---|---|---|---|
| T01 Normal input | practice-data.csv | 24 valid | 24 valid, 0 rejected | PASS |
| T02 Missing or empty input | synthetic-test-missing.csv | Rejected: missing value | Rejected: missing value | PASS |
| T03 Constraint violation | synthetic-test-invalid.csv | Rejected: 150 °C out of range | Rejected: outside -40 to 125 C | PASS |

Full details and evidence are in `outputs/validation-template.csv` and `outputs/test-log.txt`.

## Limitations

- **Status is not checked against value vs. threshold.** In the practice data, status does not follow a clear rule. For example, SAMPLE-0016 and SAMPLE-0022 are `pending` while below their thresholds, and SAMPLE-0009 and SAMPLE-0019 are `closed` while above them. The spec therefore treats `status` as set by the monitoring system, and only checks that it is one of the allowed values.
- **Units and ranges are my assumptions**, since the data dictionary does not define them. They should be confirmed against real sensor hardware.
- **Whole numbers only.** A real ADC reading converted to engineering units could have decimals. Supporting that would need a precision rule (e.g. one decimal place).
- **Only three test cases.** Other checks in the script (duplicate IDs, bad timestamp format, unknown sensor, empty file) are implemented but were not part of the recorded tests.
- **No firmware data structure.** A firmware representation (e.g. a C struct) is out of scope for this task. The interface is defined at the data/record level.
