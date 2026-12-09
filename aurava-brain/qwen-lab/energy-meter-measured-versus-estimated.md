# An energy meter that keeps measured and estimated apart

State: proposed. Unit tests, a random-input test and a check in a real browser; the meter had no open finding after the
last independent review round, but its installer did, so nothing is installed. One installation, December 2026.
Category: monitoring, data design.

## Problem
A status page should show electricity use and the expected bill for a 30-day period. Only part of the draw can be
measured (the graphics cards report their own watts). The processor, the base load and the power-supply loss have to
be estimated, and the page is down sometimes. The risk is a number that looks measured and is not.

## Practice
- **Store what was observed; compute estimates when the report is read.** The record holds seconds, measured
  watt-hours and processor load. A corrected base load or price then corrects the whole period, not only the future.
- **Show measured and estimated in separate rows and colours.** Never add them into one unlabelled figure.
- **A partial reading counts as no reading.** One silent card would otherwise be counted as 0 W and shown as measured.
  A device that disappears from the list is "no reading" as well; remember the most devices seen since start.
- **Fill gaps, never hide them.** Page down but machine up: the period's typical draw, shown as estimated. Machine off
  (before boot time): zero. When the boot time cannot be read, this design counts the gap as off. That can under-count
  and is a known weakness: such a gap is unknown, not measured zero, and a better design would label it so.
- **A read never writes.** Only the sampler records; the report endpoint reads. One writer, decided by a lock; any
  other copy only displays.
- **"Recording" means the last save worked.** Take the recorder role only after a confirming save. A failed save shows
  "not saving" and is retried; the record stays in memory.
- **Key day totals by the reader's local date,** not by UTC hours, so "today" and the period boundaries match the
  calendar on the bill. Keep the record's time zone with the record; a changed zone applies to a new record only.
- **Limit what a record may contain** (dates, seconds per day, watts per reading, stored energy at most what the
  reading time allows). A record outside the limits is set aside under a new name, never deleted, and a new one starts.
- **A clock set back must not inflate the projection.** The time basis of a period is never shorter than the time
  recorded in it on the steady clock: `elapsed = max(wall-clock elapsed, sampled seconds + gap seconds)`.
- **Settings without a write endpoint.** The page was strictly read-only, so page settings stay in the browser and
  travel as a few checked query parameters; settings for everyone live in a file edited by hand.
- **Defaults are assumptions and are labelled as such.** A price nobody entered is shown as an estimated price.

## Rejected, with reasons
- A write endpoint to save settings: breaks a read-only contract and adds an input surface.
- Hourly UTC buckets: thirty times the data, and day boundaries in the wrong time zone.
- Trimming history after the period: saves a few bytes per day and loses the previous bill.
- Reading processor power from a privileged interface: not worth widening the service's rights.

## Evidence and limits
Random hostile input (20,000 rounds over four seeds: record files, settings, clocks, readings, queries) found one
defect: a record without a "last sample" entry was accepted and then made every sample raise, so nothing was recorded.
The watt constants are typical figures of the parts, not a calibration; one reading from a plug-in watt meter would
calibrate the base load. Not validated against a real bill.
