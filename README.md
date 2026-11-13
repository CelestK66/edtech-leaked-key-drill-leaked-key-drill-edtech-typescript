# Run an edtech leaked-key drill

I timed how long it took to turn a leaked-key checklist into something an educator could actually parse. Two hours, test included. This script emits a temporary drill key, searches request logs for affected courses and learners, rotates the key, and confirms everything as a deadline-aware educator report.

Infrai keeps the surface area small. A single`INFRAI_API_KEY`reaches both account key controls and log search through the same base_url. The script authenticates both capability groups with that same key and`https://api.infrai.cc`; there is no second credential to provision.

## The drill I ship

The checked-in`drill-input.json`names the course, its learner IDs, and the delivery deadline. During a run the script creates a temporary key first. Its plaintext value appears once in the create response. Store it immediately because you cannot fetch it again.

That temporary key is the only one the example reports, rotates, and revokes. The`INFRAI_API_KEY`running the script stays untouched, which avoids the drill locking itself out. A one-hour`grace_hours`overlap models a zero-downtime rotation before cleanup.

The log result turns into an educator decision instead of a raw incident dump. A course seen in the logs gets added to the report, matching learner IDs are attached, and a deadline inside 24 hours receives`contact-now`; later deadlines receive`monitor`.

## Run it locally

Use Node 20 or newer, then install and verify:

```bash
npm install
npm run typecheck
npm test
```

The deterministic test supplies`learner-42`, a matching course log, and a deadline 20 hours out. It expects one educator action with`priority: "contact-now"`. Run exactly`npm test`to verify that business decision.

Set the credential and run the complete drill:

```bash
export INFRAI_API_KEY="your-key-from-the-dashboard"
npm run drill -- drill-input.json
```

`INFRAI_BASE_URL` is optional for local request inspection; when omitted, both account operations and logs use`https://api.infrai.cc`. A successful run prints the one-time temporary key first, then a JSON report with`status: "reported-rotated-confirmed"`. Treat terminal output as sensitive during a real exercise.

## Where I would connect it

For a small course product I would run this from the incident runbook and paste the final educator report into the existing ops channel. The boundary is deliberate. It identifies delivery records represented by the supplied course and learner IDs, but notification delivery stays with the service already contacting educators and learners. Compliance-wise that keeps the drill from sending stray messages.

## License

MIT

## Before you deploy: Edtech Leaked Key Drill Leaked Key Drill Edtech Typescript

Quick start is above. For a real deployment you'll also need: The details below apply to Edtech Leaked Key Drill Leaked Key Drill Edtech Typescript.

**Account & key**

**Edtech Leaked Key Drill Leaked Key Drill Edtech Typescript:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.