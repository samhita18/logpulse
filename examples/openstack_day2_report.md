# LogPulse — Day 2 Incident Intelligence Report (openstack / openstack_normal1)

> Day 2 — event correlation, incident prediction, recommendations and advisor, built on verified Day 1 anomalies.

## Executive Summary

Day 2 analysed 13 Day 1 anomalies from openstack and formed 8 incident(s) (1 spanning several services). Top incident INC-008 (critical, high confidence) started 2017-05-16T06:25:00; possible initiating event: HTTP 5xx error spike in nova-api. No forward-looking risk was predicted with enough support. 8 action plan(s); first: HTTP 5xx error spike in nova-api (high priority). Evidence review: 56 finding(s) verified, 0 not verified.

- Incidents: 8 (1 multi-service)
- Predictions: 1 (ongoing 1, forecast breaches 0); cutoff 2017-05-16T06:26:00
- Action plans: 8 (47 actions)
- Evidence review: 56 verified, 0 not verified

## Incidents

### INC-008 — HTTP 5xx error spike in nova-api (`critical`, confidence `high`, verified)
- Window: `2017-05-16T06:25:00` → `2017-05-16T06:30:00`; services: nova-api
- Possible initiating event: HTTP 5xx error spike in `nova-api` (ANM-001). Earliest anomaly in the incident and linked to later anomalies by shared identifiers. Temporal order suggests, but does not prove, causality.
- Observed relationships: same_event_type, same_request; inferred: temporal_proximity
  - `2017-05-16T06:25:00` nova-api: HTTP 5xx error spike (critical)
  - `2017-05-16T06:25:00` nova-api: Error rate spike (high)
  - `2017-05-16T06:25:02.869000` nova-api: Anomalous activity in nova-api (critical)
  - `2017-05-16T06:25:02.869000` nova-api: Authentication or token validation issue (critical)
  - `2017-05-16T06:25:02.870000` nova-api: Anomalous activity in nova-api (high)

### INC-003 — Multivariate feature deviation in nova-scheduler → also nova-compute (`high`, confidence `low`, verified)
- Window: `2017-05-16T04:00:00` → `2017-05-16T04:05:00`; services: nova-scheduler, nova-compute
- Possible initiating event: Multivariate feature deviation in nova-scheduler in `nova-scheduler` (ANM-003). Earliest anomaly in the incident. Temporal order suggests, but does not prove, causality.
- Observed relationships: none; inferred: temporal_proximity
- Alternative explanation: Coincidence: the anomalies only overlap in time (e.g. a scheduled job or load burst hitting several components).
- Alternative explanation: Legitimate workload increase could explain volume-based anomalies.
  - `2017-05-16T04:00:00` nova-scheduler: Multivariate feature deviation in nova-scheduler (high)
  - `2017-05-16T04:00:00` nova-compute: Multivariate feature deviation in nova-compute (medium)

### INC-004 — Multivariate feature deviation in nova-scheduler (`high`, confidence `low`, verified)
- Window: `2017-05-16T04:30:00` → `2017-05-16T04:35:00`; services: nova-scheduler
- Possible initiating event: Multivariate feature deviation in nova-scheduler in `nova-scheduler` (ANM-004). Earliest anomaly in the incident. Temporal order suggests, but does not prove, causality.
- Observed relationships: none; inferred: none
- Alternative explanation: Isolated anomaly: no other anomaly was linked to it.
- Alternative explanation: Legitimate workload increase could explain volume-based anomalies.
  - `2017-05-16T04:30:00` nova-scheduler: Multivariate feature deviation in nova-scheduler (high)

### INC-005 — Multivariate feature deviation in nova-scheduler (`high`, confidence `low`, verified)
- Window: `2017-05-16T04:55:00` → `2017-05-16T05:00:00`; services: nova-scheduler
- Possible initiating event: Multivariate feature deviation in nova-scheduler in `nova-scheduler` (ANM-005). Earliest anomaly in the incident. Temporal order suggests, but does not prove, causality.
- Observed relationships: none; inferred: none
- Alternative explanation: Isolated anomaly: no other anomaly was linked to it.
- Alternative explanation: Legitimate workload increase could explain volume-based anomalies.
  - `2017-05-16T04:55:00` nova-scheduler: Multivariate feature deviation in nova-scheduler (high)

### INC-006 — Multivariate feature deviation in nova-scheduler (`high`, confidence `low`, verified)
- Window: `2017-05-16T05:35:00` → `2017-05-16T05:40:00`; services: nova-scheduler
- Possible initiating event: Multivariate feature deviation in nova-scheduler in `nova-scheduler` (ANM-006). Earliest anomaly in the incident. Temporal order suggests, but does not prove, causality.
- Observed relationships: none; inferred: none
- Alternative explanation: Isolated anomaly: no other anomaly was linked to it.
- Alternative explanation: Legitimate workload increase could explain volume-based anomalies.
  - `2017-05-16T05:35:00` nova-scheduler: Multivariate feature deviation in nova-scheduler (high)

### INC-007 — Multivariate feature deviation in nova-scheduler (`high`, confidence `low`, verified)
- Window: `2017-05-16T06:10:00` → `2017-05-16T06:15:00`; services: nova-scheduler
- Possible initiating event: Multivariate feature deviation in nova-scheduler in `nova-scheduler` (ANM-007). Earliest anomaly in the incident. Temporal order suggests, but does not prove, causality.
- Observed relationships: none; inferred: none
- Alternative explanation: Isolated anomaly: no other anomaly was linked to it.
- Alternative explanation: Legitimate workload increase could explain volume-based anomalies.
  - `2017-05-16T06:10:00` nova-scheduler: Multivariate feature deviation in nova-scheduler (high)

### INC-002 — Application exception or runtime error in nova-compute (`high`, confidence `low`, verified)
- Window: `2017-05-16T03:19:45.356000` → `2017-05-16T03:19:45.356000`; services: nova-compute
- Possible initiating event: Application exception or runtime error in `nova-compute` (ANM-010). Earliest anomaly in the incident. Temporal order suggests, but does not prove, causality.
- Observed relationships: none; inferred: none
- Alternative explanation: Isolated anomaly: no other anomaly was linked to it.
  - `2017-05-16T03:19:45.356000` nova-compute: Application exception or runtime error (high)

### INC-001 — Multivariate feature deviation in nova-api (`medium`, confidence `low`, verified)
- Window: `2017-05-16T03:10:00` → `2017-05-16T03:15:00`; services: nova-api
- Possible initiating event: Multivariate feature deviation in nova-api in `nova-api` (ANM-013). Earliest anomaly in the incident. Temporal order suggests, but does not prove, causality.
- Observed relationships: none; inferred: none
- Alternative explanation: Isolated anomaly: no other anomaly was linked to it.
- Alternative explanation: Legitimate workload increase could explain volume-based anomalies.
  - `2017-05-16T03:10:00` nova-api: Multivariate feature deviation in nova-api (medium)

## Predictions

| ID | Service | Type | Risk | Issue | Model |
|---|---|---|---|---|---|
| PRED-001 | nova-api | ongoing_incident | medium (54.0) | Anomaly is already occurring at the cutoff (current state, not a prediction) | heuristic_risk |

Supervised model: trained — Model beats the persistence baseline on held-out data, so its score is one risk signal (uncalibrated). Labels come from Day 1 detections, not independent failure labels.


## Recommended Actions

### 1. [high] HTTP 5xx error spike in nova-api (incident_response)
- **diagnostic**: Check that the identity/token service is reachable and healthy from the affected service. Expected impact: Identifies whether the identity dependency, time sync or credentials cause the failures. Recovery time: unknown.
- **diagnostic**: Compare clocks between the service and the identity service (token expiry depends on time sync). Expected impact: Identifies whether the identity dependency, time sync or credentials cause the failures. Recovery time: unknown.
- **diagnostic**: Read the first exception in the incident timeline (the earliest is most informative). Expected impact: Identifies the triggering error and whether a change caused it. Recovery time: unknown.
- **diagnostic**: Check whether a deploy or config change happened right before the first error. Expected impact: Identifies the triggering error and whether a change caused it. Recovery time: unknown.
- **mitigation**: Re-issue or rotate the credentials/tokens used by the affected service — requires human approval. Expected impact: Restores authenticated requests if the cause is a stale credential or middleware state. Recovery time: unknown.
- **mitigation**: Restart the authentication middleware on the affected service — requires human approval. Expected impact: Restores authenticated requests if the cause is a stale credential or middleware state. Recovery time: unknown.

### 2. [medium] Multivariate feature deviation in nova-scheduler → also nova-compute (incident_response)
- **diagnostic**: Compare the resource inventory reported by the service with what the scheduler/database believes. Expected impact: Confirms whether inventory is out of sync or exhausted. Recovery time: unknown.
- **diagnostic**: Check for instances present in the database but not on the host (or vice versa). Expected impact: Confirms whether inventory is out of sync or exhausted. Recovery time: unknown.
- **diagnostic**: Find which component/template produces the burst. Expected impact: Distinguishes a retry storm from normal load. Recovery time: unknown.
- **diagnostic**: Check whether it is a retry loop or a legitimate workload increase. Expected impact: Distinguishes a retry storm from normal load. Recovery time: unknown.
- **mitigation**: Reconcile the resource inventory (e.g. run the service's sync/heal routine) — requires human approval. Expected impact: Restores accurate scheduling. Recovery time: unknown.
- **mitigation**: Free or add capacity on the affected hosts — requires human approval. Expected impact: Restores accurate scheduling. Recovery time: unknown.

### 3. [medium] Multivariate feature deviation in nova-scheduler (incident_response)
- **diagnostic**: Compare the resource inventory reported by the service with what the scheduler/database believes. Expected impact: Confirms whether inventory is out of sync or exhausted. Recovery time: unknown.
- **diagnostic**: Check for instances present in the database but not on the host (or vice versa). Expected impact: Confirms whether inventory is out of sync or exhausted. Recovery time: unknown.
- **diagnostic**: Find which component/template produces the burst. Expected impact: Distinguishes a retry storm from normal load. Recovery time: unknown.
- **diagnostic**: Check whether it is a retry loop or a legitimate workload increase. Expected impact: Distinguishes a retry storm from normal load. Recovery time: unknown.
- **mitigation**: Reconcile the resource inventory (e.g. run the service's sync/heal routine) — requires human approval. Expected impact: Restores accurate scheduling. Recovery time: unknown.
- **mitigation**: Free or add capacity on the affected hosts — requires human approval. Expected impact: Restores accurate scheduling. Recovery time: unknown.

### 4. [medium] Multivariate feature deviation in nova-scheduler (incident_response)
- **diagnostic**: Compare the resource inventory reported by the service with what the scheduler/database believes. Expected impact: Confirms whether inventory is out of sync or exhausted. Recovery time: unknown.
- **diagnostic**: Check for instances present in the database but not on the host (or vice versa). Expected impact: Confirms whether inventory is out of sync or exhausted. Recovery time: unknown.
- **diagnostic**: Find which component/template produces the burst. Expected impact: Distinguishes a retry storm from normal load. Recovery time: unknown.
- **diagnostic**: Check whether it is a retry loop or a legitimate workload increase. Expected impact: Distinguishes a retry storm from normal load. Recovery time: unknown.
- **mitigation**: Reconcile the resource inventory (e.g. run the service's sync/heal routine) — requires human approval. Expected impact: Restores accurate scheduling. Recovery time: unknown.
- **mitigation**: Free or add capacity on the affected hosts — requires human approval. Expected impact: Restores accurate scheduling. Recovery time: unknown.

### 5. [medium] Multivariate feature deviation in nova-scheduler (incident_response)
- **diagnostic**: Compare the resource inventory reported by the service with what the scheduler/database believes. Expected impact: Confirms whether inventory is out of sync or exhausted. Recovery time: unknown.
- **diagnostic**: Check for instances present in the database but not on the host (or vice versa). Expected impact: Confirms whether inventory is out of sync or exhausted. Recovery time: unknown.
- **diagnostic**: Find which component/template produces the burst. Expected impact: Distinguishes a retry storm from normal load. Recovery time: unknown.
- **diagnostic**: Check whether it is a retry loop or a legitimate workload increase. Expected impact: Distinguishes a retry storm from normal load. Recovery time: unknown.
- **mitigation**: Reconcile the resource inventory (e.g. run the service's sync/heal routine) — requires human approval. Expected impact: Restores accurate scheduling. Recovery time: unknown.
- **mitigation**: Free or add capacity on the affected hosts — requires human approval. Expected impact: Restores accurate scheduling. Recovery time: unknown.

### 6. [medium] Multivariate feature deviation in nova-scheduler (incident_response)
- **diagnostic**: Compare the resource inventory reported by the service with what the scheduler/database believes. Expected impact: Confirms whether inventory is out of sync or exhausted. Recovery time: unknown.
- **diagnostic**: Check for instances present in the database but not on the host (or vice versa). Expected impact: Confirms whether inventory is out of sync or exhausted. Recovery time: unknown.
- **diagnostic**: Find which component/template produces the burst. Expected impact: Distinguishes a retry storm from normal load. Recovery time: unknown.
- **diagnostic**: Check whether it is a retry loop or a legitimate workload increase. Expected impact: Distinguishes a retry storm from normal load. Recovery time: unknown.
- **mitigation**: Reconcile the resource inventory (e.g. run the service's sync/heal routine) — requires human approval. Expected impact: Restores accurate scheduling. Recovery time: unknown.
- **mitigation**: Free or add capacity on the affected hosts — requires human approval. Expected impact: Restores accurate scheduling. Recovery time: unknown.

### 7. [medium] Application exception or runtime error in nova-compute (incident_response)
- **diagnostic**: Read the first exception in the incident timeline (the earliest is most informative). Expected impact: Identifies the triggering error and whether a change caused it. Recovery time: unknown.
- **diagnostic**: Check whether a deploy or config change happened right before the first error. Expected impact: Identifies the triggering error and whether a change caused it. Recovery time: unknown.
- **diagnostic**: Read the warning text and check the state it reports. Expected impact: Decides if the warning is benign or escalating. Recovery time: unknown.
- **diagnostic**: Track whether its frequency is increasing. Expected impact: Decides if the warning is benign or escalating. Recovery time: unknown.
- **mitigation**: Roll back the most recent change if it lines up with the first error — requires human approval. Expected impact: Clears a bad state or a faulty change. Recovery time: unknown.
- **mitigation**: Restart the affected service instance — requires human approval. Expected impact: Clears a bad state or a faulty change. Recovery time: unknown.

### 8. [medium] Multivariate feature deviation in nova-api (incident_response)
- **diagnostic**: Find which component/template produces the burst. Expected impact: Distinguishes a retry storm from normal load. Recovery time: unknown.
- **diagnostic**: Check whether it is a retry loop or a legitimate workload increase. Expected impact: Distinguishes a retry storm from normal load. Recovery time: unknown.
- **diagnostic**: Read the first exception in the incident timeline (the earliest is most informative). Expected impact: Identifies the triggering error and whether a change caused it. Recovery time: unknown.
- **diagnostic**: Check whether a deploy or config change happened right before the first error. Expected impact: Identifies the triggering error and whether a change caused it. Recovery time: unknown.
- **mitigation**: Throttle or rate-limit the noisy client/job — requires human approval. Expected impact: Stops runaway activity. Recovery time: unknown.

## Limitations

- Actions come from generic playbooks (not company runbooks); none are executed automatically.
- Expected recovery time is unknown: logs do not show how long fixes take.
- Risk scores are heuristic (0-100) and are not calibrated failure probabilities.
- Root-cause candidates are inferred from temporal order and shared identifiers, not confirmed causality.
