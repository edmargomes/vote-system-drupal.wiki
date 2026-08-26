# Load Testing

This page explains how to run the k6 load test included in `scripts/k6-load-test.js`. The test uses the official `grafana/k6` Docker image and drives the Lando environment at `http://voting-system.lndo.site` through five load stages, peaking at 100 concurrent virtual users (VUs). Its primary goal is to prove that the vote endpoint preserves data integrity — exactly one row per user per question in `voting_vote` — even under maximum concurrency.

## Prerequisites

Follow these steps in order before running the test.

### Step 1 — Start the environment

```bash
lando start
```

Verify the site is reachable:

```bash
curl -o /dev/null -s -w "%{http_code}\n" http://voting-system.lndo.site/api/v1/questions
```

Expected output: `200`. If you receive a `000` or connection error, wait a few seconds and retry.

### Step 2 — Create the 100 load-test users

The test script derives a username from the VU index (`loadtest_user_1` through `loadtest_user_100`). Create all 100 accounts with:

```bash
for i in $(seq 1 100); do
  lando drush user:create "loadtest_user_${i}" --password=loadtest_pass || true
done
```

The `|| true` makes the loop idempotent — re-running it after a partial failure is safe. Verify the first user was created:

```bash
lando drush user:information loadtest_user_1
```

### Step 3 — Grant the `vote` permission to load-test users

The vote endpoint requires the `vote` permission. Assign each load-test user to a Drupal role that carries it. If a dedicated role already exists (for example, `voter`), run:

```bash
for i in $(seq 1 100); do
  lando drush user:role:add voter "loadtest_user_${i}"
done
```

Alternatively, manage roles visually through the Drupal admin UI at `/admin/people`. The screenshot below shows the People page where you can filter by username and edit roles in bulk.

![Drupal admin People page — manage users and roles](screenshots/admin/load-test-01-admin-people.png)

> **Note:** If no role with the `vote` permission exists yet, create one at `/admin/people/roles`, grant it the `vote` permission at `/admin/people/permissions`, then assign it to the load-test users as shown above.

### Step 4 — Obtain QUESTION_UUID and OPTION_UUID

The test requires a live, open voting question. Query the database to find eligible UUIDs:

```bash
lando drush sql:query "
  SELECT vq.uuid AS question_uuid, vq.title, vo.uuid AS option_uuid, vo.label
  FROM voting_question vq
  JOIN voting_option vo ON vo.question_id = vq.id
  WHERE vq.status = 1
  ORDER BY vq.id
  LIMIT 10;
"
```

Pick a `question_uuid` and any `option_uuid` from the results, then export them:

```bash
export BASE_URL=http://voting-system.lndo.site
export QUESTION_UUID=<question-uuid-here>
export OPTION_UUID=<option-uuid-here>
```

The Voting Questions admin list at `/admin/content/voting-questions` is another place to locate questions and confirm their status before testing.

![Voting questions admin list — locate questions and confirm they are open](screenshots/admin/load-test-02-voting-questions.png)

> **Important:** Choose a question with no `closes_at` date, or set it far in the future. If the question expires mid-run, the endpoint will return 4xx responses for all remaining VUs and the test will fail.

### Step 5 — Verify auth before the test

Confirm that Basic Auth works for the test credentials before committing to a full run:

```bash
curl -s -u loadtest_user_1:loadtest_pass \
  "${BASE_URL}/api/v1/questions" | python3 -m json.tool | head -20
```

Expected: HTTP 200 with a JSON array of questions. If you receive 401 or 403, re-check the role assignment from Step 3.

## Running the test

### Using the Lando shortcut

```bash
lando load-test
```

This requires `BASE_URL`, `QUESTION_UUID`, and `OPTION_UUID` to be exported in the current shell (see Step 4). The shortcut starts the k6 web dashboard at `http://localhost:5665` and exports the HTML report to `scripts/load-test-report.html` after the run.

> **Note:** The `lando load-test` shortcut runs on the host service and passes the current shell's environment variables to Docker. On some Lando versions this forwarding may not work as expected. If you see an error about missing `QUESTION_UUID` inside the container, use the `docker run` command below instead.

### Using Docker directly (standard run with dashboard)

```bash
docker run --rm -i \
  --network host \
  -e K6_WEB_DASHBOARD=true \
  -e K6_WEB_DASHBOARD_OPEN=true \
  -e K6_WEB_DASHBOARD_PORT=5665 \
  -e BASE_URL=$BASE_URL \
  -e QUESTION_UUID=$QUESTION_UUID \
  -e OPTION_UUID=$OPTION_UUID \
  -v $PWD/scripts:/scripts \
  grafana/k6 run /scripts/k6-load-test.js
```

While the test runs, open `http://localhost:5665` in your browser to watch real-time metrics: VU count, request rate, error rate, and response-time percentiles.

### Using Docker with persistent HTML report export

```bash
docker run --rm -i \
  --network host \
  -e K6_WEB_DASHBOARD=true \
  -e K6_WEB_DASHBOARD_EXPORT=/scripts/load-test-report.html \
  -e BASE_URL=$BASE_URL \
  -e QUESTION_UUID=$QUESTION_UUID \
  -e OPTION_UUID=$OPTION_UUID \
  -v $PWD/scripts:/scripts \
  grafana/k6 run /scripts/k6-load-test.js
```

After the run completes, open `scripts/load-test-report.html` in a browser for a full interactive breakdown of every metric across all five stages.

## Interpreting results

k6 prints `PASS` or `FAIL` at the end of the run based on the configured thresholds. The table below lists every criterion:

| Metric | Threshold | Fail condition |
|--------|-----------|----------------|
| `http_req_duration p(95)` | < 500 ms | p(95) ≥ 500 ms across all requests |
| `http_req_failed` (built-in) | < 1 % | any network-level failure rate ≥ 1 % |
| `errors` (custom rate) | < 1 % | non-409 4xx or any 5xx ≥ 1 % |
| HTTP 409 on duplicate vote | Expected | must NOT be counted as an error |
| HTTP 500 or DB integrity error | 0 | any 500 means the unique constraint or transaction is broken |
| Questions list HTTP 200 | 100 % | any non-200 on `GET /api/v1/questions` increments `errors` |

After the run, scan the k6 output for any `status=500` lines. Zero 500 responses is the key data-integrity signal — it confirms that concurrent writes are serialised correctly by the database unique constraint and that no duplicate votes slipped through.

HTTP 409 responses are intentional: once a VU has cast its vote in the first iteration, subsequent iterations within the same VU return 409 (duplicate vote). The test explicitly excludes 409 from the `errors` custom metric.

## Post-run integrity check

After a successful run with 100 VUs, run this query to confirm exactly 100 rows were written for the test question:

```bash
lando drush sql:query "
  SELECT COUNT(*) FROM voting_vote WHERE question_id = (
    SELECT id FROM voting_question WHERE uuid = '$QUESTION_UUID'
  );
"
```

Expected output: `100`. Any other value indicates a data-integrity failure — either duplicate votes were inserted or some VUs were blocked from voting due to a permission or auth error.

## Known limitations

- **Linux only for `--network host`.** The `--network host` flag is not supported on Docker Desktop for macOS. On macOS, replace it with `--add-host=voting-system.lndo.site:<lando-proxy-IP>` (find the IP with `lando info | grep proxy`) or run the test from a Linux environment.
- **Question expiry mid-run.** If `closes_at` passes during the test, the vote endpoint begins returning 4xx for all remaining requests and the `errors` threshold will be breached. Always use a question with no expiry or one set well in the future.
- **Env var forwarding with `lando load-test`.** On some Lando versions, shell env vars are not forwarded to the Docker container by the host-service runner. If `QUESTION_UUID` arrives empty, fall back to the raw `docker run` command in the section above.
- **Image pinning for CI.** The commands above use `grafana/k6` (latest tag). For reproducible CI runs, pin to a specific version such as `grafana/k6:0.54.0` to avoid unexpected behaviour from upstream updates.

## Next Steps

- [Running Tests](Running-Tests) — run the PHPUnit unit, kernel, and contract test suites.
- [Vote Flow](Developer-Vote-Flow) — understand the API request/response lifecycle that the load test exercises.
- [Endpoints Reference](Developer-Endpoints) — full reference for every API endpoint, including the `/vote` write path.
