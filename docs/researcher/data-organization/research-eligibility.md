# Research Eligibility

This page states which ROAR runs can be used for research in the PostgreSQL databases of the new backend. It replaces the Firestore fields `testData` and `demoData`, which do not exist in PostgreSQL.

A run has no research marker of its own. Three sources in the core database decide whether a run is eligible.

## Kinds of data

| Kind | Meaning | Marker |
|------|---------|--------|
| Demo | Synthetic people in demo districts, used for sales demos and training | `users.purpose = 'demo'` |
| Excluded | Real people whose data must be left out, for example a pilot or an opt-out | A row in `user_research_exclusions`, or `administrations.excluded_from_research IS NOT NULL` |
| Production | Real people whose data can be used | `users.purpose = 'production'` and no exclusion applies |

`purpose` is set when a user, org, or administration is created and never changes. Database triggers keep demo and production data apart: a demo user has memberships in demo orgs only, and is assigned to demo administrations only.

## Sources

All tables are in the PostgreSQL schema `app`.

| Database | Table | Column | Type | Meaning |
|----------|-------|--------|------|---------|
| Core | `users` | `purpose` | `data_purpose` enum (`production`, `demo`), not null, default `production` | `demo` marks a synthetic person |
| Core | `user_research_exclusions` | `user_id` | uuid, not null | The excluded user |
| Core | `user_research_exclusions` | `exclude_from` | timestamptz, not null | Start of the exclusion window |
| Core | `user_research_exclusions` | `exclude_until` | timestamptz, not null | End of the exclusion window |
| Core | `administrations` | `excluded_from_research` | timestamptz, nullable | The time of the exclusion. `NULL` means not excluded. |
| Assessment | `runs` | `user_id` | uuid, not null | The user of the run |
| Assessment | `runs` | `administration_id` | uuid, not null | The administration of the run |
| Assessment | `runs` | `created_at` | timestamptz, not null | The start of the run |
| Assessment | `runs` | `deleted_at` | timestamptz, nullable | Set when the run is deleted |
| Assessment | `runs` | `is_anonymous` | boolean, not null, default `false` | A run with no administration |

Notes on these columns:

- A user can have more than one exclusion window. A window always has an end: `exclude_from < exclude_until`.
- `administrations.excluded_from_research` is a timestamp, not a boolean. When it is set, `excluded_from_research_by` and `excluded_from_research_reason` are set too.
- An anonymous run has `is_anonymous = true` and the administration ID `00000000-0000-0000-0000-000000000000`. No administration has this ID.
- `runs.use_for_reporting` and `runs.reliable_run` select runs for score reports. They are not research markers.

## The rule

A run is eligible for research only when all of these are true:

1. The user of the run has `users.purpose = 'production'`.
2. No `user_research_exclusions` row of the user covers the start of the run: no row has `exclude_from <= runs.created_at` and `runs.created_at < exclude_until`. The start of a window is inclusive, the end is exclusive.
3. The administration of the run has `administrations.excluded_from_research IS NULL`.
4. The run has `runs.deleted_at IS NULL`.
5. The run has `runs.is_anonymous = false`.

## How to apply the rule

Runs are in the assessment database, which has no `users` table. Read the core database first, then the runs.

Step 1, core database: read the production users, their exclusion windows, and the eligible administrations.

```sql
-- Core database
SELECT id FROM app.users WHERE purpose = 'production';

SELECT user_id, exclude_from, exclude_until FROM app.user_research_exclusions;

SELECT id FROM app.administrations WHERE excluded_from_research IS NULL;
```

Step 2, assessment database: read the runs of those users and administrations. `eligible_users`, `eligible_administrations`, and `exclusions` stand for the results of step 1. They are not tables in the assessment database.

```sql
-- Assessment database
SELECT r.*
FROM app.runs r
WHERE r.deleted_at IS NULL
  AND r.is_anonymous = false
  AND r.user_id IN (SELECT id FROM eligible_users)
  AND r.administration_id IN (SELECT id FROM eligible_administrations)
  AND NOT EXISTS (
    SELECT 1
    FROM exclusions e
    WHERE e.user_id = r.user_id
      AND e.exclude_from <= r.created_at
      AND r.created_at < e.exclude_until
  );
```

## Counts across districts

Every count across districts leaves out demo data with `purpose = 'production'`:

- **Districts**: `app.orgs` with `org_type = 'district'` and `purpose = 'production'`.
- **Students**: `app.users` with `user_type = 'student'` and `purpose = 'production'`.
- **Runs**: runs whose user has `purpose = 'production'`, read as in the two steps above.

A count of runs also leaves out the foundational composite run, which has `task_id = '00000000-0000-0000-0000-0000000c0a17'`. That run is an aggregate of other runs, not an assessment attempt.
