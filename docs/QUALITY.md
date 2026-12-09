# Quality and release checklist

## Manual smoke checks (not yet executed)

| Scenario | Expected behavior |
|---|---|
| Open HTML in browser | Landing screen loads |
| Register with fictitious details | Demo dashboard opens |
| Choose or drop a sample file | File selection is reflected in UI |
| Start analysis | Simulated progress and example feedback appear |
| Resize browser | Layout remains usable |
| Cancel deletion | Item is not removed by that interaction |

## Security and privacy

This is not an authentication or document-processing service. Do not upload actual personal resumes or enter real passwords. Review DOM insertion and user-controlled file names before connecting a backend.

## Measurement plan

Measure page load with Lighthouse on a documented device, and record browser smoke-test results. A real backend would require separate latency, accuracy and privacy evaluation. No verified metrics are claimed.
