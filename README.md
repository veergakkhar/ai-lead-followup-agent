# AI Lead Follow-up Agent
Form → Gemini scores the lead and drafts a reply → saved in Postgres → human approval → email sent → status updated.

**Stack:** n8n, Gemini, Supabase (Postgres), Gmail

**Reliability:** retries on the AI and update steps, plus email alerts on failure.

**Testing:** 21/30 sample leads matched manual labels. All 15 junk leads were scored low.

**Limitation:** scoring is strict, so some genuine leads get low scores.

## Setup
Import the JSON into n8n, add your own credentials and run this SQL:

```sql
create table leads (
  id bigint generated always as identity primary key,
  created_at timestamptz default now(),
  name text,
  email text,
  business_need text,
  budget numeric,
  score int,
  reason text,
  draft_reply text,
  status text default 'pending'
);
alter table leads enable row level security;
```
