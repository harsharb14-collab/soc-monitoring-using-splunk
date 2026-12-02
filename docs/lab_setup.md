# Lab Setup

## 1. Create an index
In Splunk, create an index named `soc_lab` (Settings → Indexes → New Index).

## 2. Add the sample data
Use Add Data → Upload and select `data/sample_auth.log`. Choose the `soc_lab` index and configure the source type as `linux_secure` or the exact source type you will use in the searches.

## 3. Validate ingestion
Run:

```spl
index=soc_lab
| stats count by sourcetype source
```

Confirm that events are present and that the sourcetype matches the SPL searches. If you chose a different sourcetype, update the searches accordingly.

## 4. Run the detections
Open Search & Reporting and run each SPL file in `spl/`. The sample data is intentionally small and synthetic; it is suitable for learning SPL syntax, not performance testing.

## 5. Optional alert
After validating the repeated-failures search, save it as an alert in your lab environment. A threshold of three failures is only a demonstration setting. Tune thresholds, time windows, suppression, and response actions for the environment and its baseline.
