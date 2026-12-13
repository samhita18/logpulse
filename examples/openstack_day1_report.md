# LogPulse — Day 1 Multi-Agent Intelligence Report (openstack / openstack_normal1)

> **Scope:** Day 1 Early Anomaly Detection & Evidence Verification. Does not assert future incident prediction, cross-service root cause analysis, or automated remediation.

## Executive Summary

Day 1 multi-agent analysis of openstack/openstack_normal1 (52311 records) verified 13 anomalous observation(s) across services nova-api, nova-compute, nova-scheduler. Top finding: HTTP 5xx error spike (score 95.0, severity critical).

## Dataset & Time Windows

- **Dataset / Run:** `openstack` / `openstack_normal1`
- **Total Records:** 52311
- **Baseline Period:** 2017-05-16T00:00:00 to 2017-05-16T03:15:00 (`chronological_split`)
- **Evaluation Period:** 2017-05-16T00:00:00.008000 to 2017-05-16T06:25:02.870000
- **Verified Anomalies:** 13 | **Unresolved Findings:** 0

## Ranked Validated Anomalies

### ANM-001 — HTTP 5xx error spike (`critical`, score: 95.0)
- **Service / Component:** `nova-api` / `(multiple)`
- **Time Window:** `2017-05-16T06:25:00` → `2017-05-16T06:30:00`
- **Detectors:** statistical_detector
- **Summary:** HTTP 5xx error spike in nova-api: observed 0.25 vs baseline 0 (robust z=25.00 via floor_fallback, n=4).
  - Metric `http_5xx_rate`: observed=0.25 vs baseline=0.0 (n=4)
- **Supporting Evidence Snippet:**
```text
[5f0b8cca-b918-439e-9f48-52767ecf6780_openstack_normal1.log:52303] nova-api.log.1.2017-05-16_13:53:08 2017-05-16 06:25:00.297 25746 INFO nova.osapi_compute.wsgi.server [req-ffffa1dc-91b8-4689-8f8d-de9f331b4fc9 113d3a99c3da401fbd62cc2caa5b96d2 54fadb412c4e40cdbaed9335e4c35a9e - - -] 10.11.10.1 "GET /v2/54fadb412c4e40cdbaed9335e4c35a9e/servers/detail HTTP/1.1" status: 200 len: 1893 time: 0.3590829
```

### ANM-002 — Anomalous activity in nova-api (`critical`, score: 88.0)
- **Service / Component:** `nova-api` / `keystonemiddleware.auth_token`
- **Time Window:** `2017-05-16T06:25:02.869000` → `2017-05-16T06:25:02.869000`
- **Detectors:** critical_event_guard
- **Summary:** Critical single observation in nova-api (keystonemiddleware.auth_token): CRITICAL severity at 2017-05-16T06:25:02.869000.
  - Metric `critical_or_5xx_event`: observed=1.0 vs baseline=0.0 (n=1)
- **Supporting Evidence Snippet:**
```text
[5f0b8cca-b918-439e-9f48-52767ecf6780_openstack_normal1.log:52311] nova-api.log.1.2017-05-16_13:53:08 2017-05-16 06:25:02.869 25746 CRITICAL keystonemiddleware.auth_token [req-1cc7d50c-25a2-46b0-a668-9c00f589160c 113d3a99c3da401fbd62cc2caa5b96d2 54fadb412c4e40cdbaed9335e4c35a9e - - -] Unable to validate token: Failed to fetch token data from identity server
```

### ANM-011 — Authentication or token validation issue (`critical`, score: 69.89)
- **Service / Component:** `nova-api` / `keystonemiddleware.auth_token`
- **Time Window:** `2017-05-16T06:25:02.869000` → `2017-05-16T06:25:02.869000`
- **Detectors:** rare_event_detector, isolation_forest
- **Summary:** Rare event EVT-0059 (Authentication or token validation issue) occurred 1 time(s) out of 52311 records (semantic risk: high). Isolation Forest flagged multivariate window deviation in nova-api (decision_score=-0.1214 < threshold=-0.0947; supporting feature deviations vs reference medians only, not causal attribution).
  - Metric `critical_count`: observed=1.0 vs baseline=0.0 (n=7)
  - Metric `error_rate`: observed=0.2857 vs baseline=0.0 (n=7)
- **Supporting Evidence Snippet:**
```text
[5f0b8cca-b918-439e-9f48-52767ecf6780_openstack_normal1.log:52303] nova-api.log.1.2017-05-16_13:53:08 2017-05-16 06:25:00.297 25746 INFO nova.osapi_compute.wsgi.server [req-ffffa1dc-91b8-4689-8f8d-de9f331b4fc9 113d3a99c3da401fbd62cc2caa5b96d2 54fadb412c4e40cdbaed9335e4c35a9e - - -] 10.11.10.1 "GET /v2/54fadb412c4e40cdbaed9335e4c35a9e/servers/detail HTTP/1.1" status: 200 len: 1893 time: 0.3590829
```

### ANM-003 — Multivariate feature deviation in nova-scheduler (`high`, score: 81.77)
- **Service / Component:** `nova-scheduler` / `(multiple)`
- **Time Window:** `2017-05-16T04:00:00` → `2017-05-16T04:05:00`
- **Detectors:** isolation_forest
- **Summary:** Isolation Forest flagged multivariate window deviation in nova-scheduler (decision_score=-0.2255 < threshold=-0.0984; supporting feature deviations vs reference medians only, not causal attribution).
  - Metric `unique_event_count`: observed=2.0 vs baseline=1.0 (n=2)
- **Supporting Evidence Snippet:**
```text
[5f0b8cca-b918-439e-9f48-52767ecf6780_openstack_normal1.log:32818] nova-scheduler.log.1.2017-05-16_13:53:08 2017-05-16 04:01:18.196 25998 INFO nova.scheduler.host_manager [req-6ac57c31-ae23-440c-ae13-f82ae538d13f - - - - -] Successfully synced instances from host 'cp-1.slowvm1.tcloud-pg0.utah.cloudlab.us'.
```

### ANM-004 — Multivariate feature deviation in nova-scheduler (`high`, score: 81.77)
- **Service / Component:** `nova-scheduler` / `(multiple)`
- **Time Window:** `2017-05-16T04:30:00` → `2017-05-16T04:35:00`
- **Detectors:** isolation_forest
- **Summary:** Isolation Forest flagged multivariate window deviation in nova-scheduler (decision_score=-0.2255 < threshold=-0.0984; supporting feature deviations vs reference medians only, not causal attribution).
  - Metric `unique_event_count`: observed=2.0 vs baseline=1.0 (n=2)
- **Supporting Evidence Snippet:**
```text
[5f0b8cca-b918-439e-9f48-52767ecf6780_openstack_normal1.log:36942] nova-scheduler.log.1.2017-05-16_13:53:08 2017-05-16 04:31:43.365 25998 INFO nova.scheduler.host_manager [req-bb266034-30e5-4e30-a915-082c637f77a3 - - - - -] Successfully synced instances from host 'cp-1.slowvm1.tcloud-pg0.utah.cloudlab.us'.
```

### ANM-005 — Multivariate feature deviation in nova-scheduler (`high`, score: 81.77)
- **Service / Component:** `nova-scheduler` / `(multiple)`
- **Time Window:** `2017-05-16T04:55:00` → `2017-05-16T05:00:00`
- **Detectors:** isolation_forest
- **Summary:** Isolation Forest flagged multivariate window deviation in nova-scheduler (decision_score=-0.2255 < threshold=-0.0984; supporting feature deviations vs reference medians only, not causal attribution).
  - Metric `unique_event_count`: observed=2.0 vs baseline=1.0 (n=2)
- **Supporting Evidence Snippet:**
```text
[5f0b8cca-b918-439e-9f48-52767ecf6780_openstack_normal1.log:40276] nova-scheduler.log.1.2017-05-16_13:53:08 2017-05-16 04:56:05.126 25998 INFO nova.scheduler.host_manager [req-92985ba0-c1e5-4065-b073-dc23c7123bbc - - - - -] Successfully synced instances from host 'cp-1.slowvm1.tcloud-pg0.utah.cloudlab.us'.
```

### ANM-006 — Multivariate feature deviation in nova-scheduler (`high`, score: 81.77)
- **Service / Component:** `nova-scheduler` / `(multiple)`
- **Time Window:** `2017-05-16T05:35:00` → `2017-05-16T05:40:00`
- **Detectors:** isolation_forest
- **Summary:** Isolation Forest flagged multivariate window deviation in nova-scheduler (decision_score=-0.2255 < threshold=-0.0984; supporting feature deviations vs reference medians only, not causal attribution).
  - Metric `unique_event_count`: observed=2.0 vs baseline=1.0 (n=2)
- **Supporting Evidence Snippet:**
```text
[5f0b8cca-b918-439e-9f48-52767ecf6780_openstack_normal1.log:45839] nova-scheduler.log.1.2017-05-16_13:53:08 2017-05-16 05:36:57.355 25998 INFO nova.scheduler.host_manager [req-a54d8db0-33a3-4891-864d-91241eb2455b - - - - -] Successfully synced instances from host 'cp-1.slowvm1.tcloud-pg0.utah.cloudlab.us'.
```

### ANM-007 — Multivariate feature deviation in nova-scheduler (`high`, score: 81.77)
- **Service / Component:** `nova-scheduler` / `(multiple)`
- **Time Window:** `2017-05-16T06:10:00` → `2017-05-16T06:15:00`
- **Detectors:** isolation_forest
- **Summary:** Isolation Forest flagged multivariate window deviation in nova-scheduler (decision_score=-0.2255 < threshold=-0.0984; supporting feature deviations vs reference medians only, not causal attribution).
  - Metric `unique_event_count`: observed=2.0 vs baseline=1.0 (n=2)
- **Supporting Evidence Snippet:**
```text
[5f0b8cca-b918-439e-9f48-52767ecf6780_openstack_normal1.log:50538] nova-scheduler.log.1.2017-05-16_13:53:08 2017-05-16 06:11:47.217 25998 INFO nova.scheduler.host_manager [req-3d7c17ca-0c1b-4eae-a908-be9b1ccc293d - - - - -] The instance sync for host 'cp-1.slowvm1.tcloud-pg0.utah.cloudlab.us' did not match. Re-created its InstanceList.
```

### ANM-008 — Error rate spike (`high`, score: 78.57)
- **Service / Component:** `nova-api` / `(multiple)`
- **Time Window:** `2017-05-16T06:25:00` → `2017-05-16T06:30:00`
- **Detectors:** statistical_detector
- **Summary:** Error rate spike in nova-api: observed 0.2857 vs baseline 0 (robust z=5.71 via floor_fallback, n=7).
  - Metric `error_rate`: observed=0.2857 vs baseline=0.0 (n=7)
- **Supporting Evidence Snippet:**
```text
[5f0b8cca-b918-439e-9f48-52767ecf6780_openstack_normal1.log:52303] nova-api.log.1.2017-05-16_13:53:08 2017-05-16 06:25:00.297 25746 INFO nova.osapi_compute.wsgi.server [req-ffffa1dc-91b8-4689-8f8d-de9f331b4fc9 113d3a99c3da401fbd62cc2caa5b96d2 54fadb412c4e40cdbaed9335e4c35a9e - - -] 10.11.10.1 "GET /v2/54fadb412c4e40cdbaed9335e4c35a9e/servers/detail HTTP/1.1" status: 200 len: 1893 time: 0.3590829
```

### ANM-009 — Anomalous activity in nova-api (`high`, score: 78.0)
- **Service / Component:** `nova-api` / `nova.osapi_compute.wsgi.server`
- **Time Window:** `2017-05-16T06:25:02.870000` → `2017-05-16T06:25:02.870000`
- **Detectors:** critical_event_guard
- **Summary:** Critical single observation in nova-api (nova.osapi_compute.wsgi.server): HTTP 503 at 2017-05-16T06:25:02.870000.
  - Metric `critical_or_5xx_event`: observed=503.0 vs baseline=0.0 (n=1)
- **Supporting Evidence Snippet:**
```text
[5f0b8cca-b918-439e-9f48-52767ecf6780_openstack_normal1.log:52312] nova-api.log.1.2017-05-16_13:53:08 2017-05-16 06:25:02.870 25746 INFO nova.osapi_compute.wsgi.server [req-1cc7d50c-25a2-46b0-a668-9c00f589160c 113d3a99c3da401fbd62cc2caa5b96d2 54fadb412c4e40cdbaed9335e4c35a9e - - -] 10.11.10.1 "GET /v2/54fadb412c4e40cdbaed9335e4c35a9e/servers/detail HTTP/1.1" status: 503 len: 323 time: 0.0080531
```

### ANM-010 — Application exception or runtime error (`high`, score: 71.53)
- **Service / Component:** `nova-compute` / `oslo_service.periodic_task`
- **Time Window:** `2017-05-16T03:19:45.356000` → `2017-05-16T03:19:45.356000`
- **Detectors:** rare_event_detector, isolation_forest
- **Summary:** Rare event EVT-0043 (Application exception or runtime error) occurred 8 time(s) out of 52311 records (semantic risk: high). Rare event EVT-0040 (Application exception or runtime error) occurred 2 time(s) out of 52311 records (semantic risk: high).
  - Metric `error_rate`: observed=0.0652 vs baseline=0.0 (n=353)
  - Metric `unique_event_count`: observed=44.0 vs baseline=28.0 (n=353)
- **Supporting Evidence Snippet:**
```text
[5f0b8cca-b918-439e-9f48-52767ecf6780_openstack_normal1.log:11423] nova-compute.log.1.2017-05-16_13:55:31 2017-05-16 01:24:26.415 2931 WARNING nova.virt.libvirt.driver [req-addc1839-2ed5-4778-b57e-5854eb7b8b09 - - - - -] couldn't obtain the vcpu count from domain id: 98e9712a-cd1a-4619-9590-2be57eb33299, exception: Requested operation is not valid: cpu affinity is not supported
```

### ANM-012 — Multivariate feature deviation in nova-compute (`medium`, score: 65.71)
- **Service / Component:** `nova-compute` / `(multiple)`
- **Time Window:** `2017-05-16T04:00:00` → `2017-05-16T04:05:00`
- **Detectors:** isolation_forest
- **Summary:** Isolation Forest flagged multivariate window deviation in nova-compute (decision_score=-0.1836 < threshold=-0.1207; supporting feature deviations vs reference medians only, not causal attribution).
  - Metric `warning_rate`: observed=0.044 vs baseline=0.0351 (n=318)
- **Supporting Evidence Snippet:**
```text
[5f0b8cca-b918-439e-9f48-52767ecf6780_openstack_normal1.log:32640] nova-compute.log.1.2017-05-16_13:55:31 2017-05-16 04:00:00.118 2931 WARNING nova.virt.libvirt.imagecache [req-addc1839-2ed5-4778-b57e-5854eb7b8b09 - - - - -] Unknown base file: /var/lib/nova/instances/_base/a489c868f0c37da93b76227c91bb03908ac0e742
```

### ANM-013 — Multivariate feature deviation in nova-api (`medium`, score: 57.3)
- **Service / Component:** `nova-api` / `(multiple)`
- **Time Window:** `2017-05-16T03:10:00` → `2017-05-16T03:15:00`
- **Detectors:** isolation_forest
- **Summary:** Isolation Forest flagged multivariate window deviation in nova-api (decision_score=-0.1239 < threshold=-0.0947; supporting feature deviations vs reference medians only, not causal attribution).
- **Supporting Evidence Snippet:**
```text
[5f0b8cca-b918-439e-9f48-52767ecf6780_openstack_normal1.log:25827] nova-api.log.1.2017-05-16_13:53:08 2017-05-16 03:10:00.246 25784 INFO nova.metadata.wsgi.server [req-15c764f8-ec65-4a57-8801-4e1dd9d07319 - - - - -] 10.11.22.140,10.11.10.1 "GET /openstack/2013-10-17 HTTP/1.1" status: 200 len: 157 time: 0.2245920
```

## Limitations & Skipped Methods

- LLM event classification fell back to deterministic heuristic rules (mistral HTTP 403: {"object":"error","message":"This model is not available in your subscription tier","type":"tier_not_allowed","param":null,"code":"1910","raw_status_code":403}).
