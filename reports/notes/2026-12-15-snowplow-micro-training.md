# Teaching Tracker Integrations with Snowplow Micro

A tracking snippet can look correct and still fail in production. The script might load without sending an event, attach the wrong application ID, or emit a payload that fails schema validation. Finding those problems after deployment makes every integration slower and puts reporting data at risk.

We built an interactive training environment that tests tracker integrations against a real local Snowplow pipeline. It combines the MediaJel universal tag, hands-on lessons, and Snowplow Micro in one Docker-backed development stack.

![MediaJel Integrations training environment](assets/integrations-training.png)

**[Watch the 17-second lesson demo](assets/snowplow-micro-demo.webm)**

## The problem with testing snippets in isolation

A browser console can confirm that a function ran, but that is only one part of an integration. We also need to know:

- Did the tag emit an event?
- Did the collector receive it?
- Does the event contain the expected application ID and properties?
- Does its payload validate against the expected Iglu schema?
- Did invalid events get quarantined instead of silently reaching reporting?

Answering those questions requires the event pipeline, not just the snippet.

## Our approach: run the real pipeline locally

The trainer starts with two commands:

```bash
bun install
bun run dev
```

The development orchestrator then:

1. Synchronizes the Iglu schemas used by MediaJel events.
2. Starts Snowplow Micro through Docker Compose.
3. Waits for Micro to become healthy.
4. Builds the universal tracker.
5. Launches the interactive training site.

Open `http://localhost:4321` to start a lesson. Micro is available through the same origin, with its API proxied at `http://localhost:9090/micro`.

The event flow looks like this:

```text
Learner's integration code
        ↓
Sandboxed iframe running the real MediaJel tag
        ↓
Same-origin /analytics/track endpoint
        ↓
Snowplow Micro collector and schema validation
        ↓
Good and bad event streams
        ↓
Lesson-specific validation checks
```

Serving the training application, tracker, and collector proxy on one origin keeps the browser setup simple. It also mirrors the first-party collection path we want integrations to use.

## A lesson checks behavior, not just code

The first lesson asks the learner to add a script tag:

```html
<script src="https://tags.cnna.io/?appId=mj-training-tag"></script>
```

The sandbox replaces the production tag and collector with their local equivalents while preserving the learner's integration code. The lesson then checks that:

1. The tag loaded and emitted a `page_view`.
2. The event has a real application ID instead of a placeholder.
3. The application ID matches `mj-training-tag`.

The learner sees both the checks and the events returned by Micro. This makes a missing or malformed event visible immediately.

![A completed lesson with three passing checks and events returned by Snowplow Micro](assets/snowplow-lesson-passed.png)

Later lessons use the same pattern for transactions, sign-ups, cart events, dataLayer listeners, network calls, iframes, impressions, and custom tags. The course currently contains 12 lessons and takes roughly 30 minutes.

## Engineering lessons from building the trainer

**Use the real event pipeline for integration tests.** A simulated collector is useful for unit tests, but schema validation and collector behavior belong in the test path when the integration depends on them.

**Keep test data synthetic and application-specific.** Each lesson uses a training application ID and resets Micro before running. Results remain repeatable and do not depend on production traffic.

**Grade outcomes that matter to the integration.** The validators inspect event types and properties returned by Micro rather than checking whether the learner typed an exact solution.

**Make the feedback immediate.** The event inspector and the validation checks appear together, so the learner can connect an implementation mistake with its effect on the pipeline.

## Try it

The full source, local setup, tracker parameters, privacy behavior, and deployment documentation are in [MediaJel/mediajel-tracker](https://github.com/MediaJel/mediajel-tracker).

To stop the local Micro container after a session:

```bash
bun run micro:down
```
