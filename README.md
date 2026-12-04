# Purchase Request Intake & Routing (n8n)

A small, importable n8n workflow that receives purchase requests over a webhook, validates the payload, and routes the request by amount. It demonstrates a practical automation pattern using a webhook trigger, Code node data normalization, validation, conditional branching, and structured webhook responses.

## What it does

- Rejects requests missing an ID, requester, department, description, valid currency code, or positive amount.
- Routes requests of **$250 or less** to low-value review, **$250.01–$5,000** to manager approval, and **above $5,000** to finance review.
- Returns a `202` response with the route for accepted requests and a `400` response with validation errors for invalid requests.
- Uses no external credentials or personal data, so the demo can run locally.

The workflow classifies and acknowledges requests. The review queues are represented by explicit response routes; it does not claim to send real approval emails or persist requests to a database.

## Run it

1. Start a local n8n instance. For example, with Docker:

   ```sh
   docker run --rm -it -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
   ```

2. Open `http://localhost:5678`, create your local owner account, and import [`workflows/purchase-request-routing.json`](workflows/purchase-request-routing.json) from **Workflows → Import from File**.
3. Save the workflow, then click **Test workflow** to listen on the test webhook URL shown in the Webhook node.
4. Send the sample request from [`examples/manager-approval.json`](examples/manager-approval.json), or use the curl command below. Replace the URL with the test URL shown by n8n.

   ```sh
   curl -X POST "http://localhost:5678/webhook-test/purchase-requests" \
     -H "Content-Type: application/json" \
     --data-binary @examples/manager-approval.json
   ```

For ongoing use, activate the workflow and send requests to its production webhook URL (`/webhook/purchase-requests`). Keep n8n behind authentication and HTTPS before exposing it outside a trusted local environment.

## Request format

```json
{
  "requestId": "PR-2026-0142",
  "requester": "Asha Perera",
  "department": "Operations",
  "description": "Replacement barcode scanner",
  "amount": 840,
  "currency": "USD"
}
```

`currency` defaults to `USD` and must be a three-letter code. Amount thresholds are illustrative and should be changed to match an organization's written approval policy before production use.

## Example responses

Accepted:

```json
{
  "ok": true,
  "requestId": "PR-2026-0142",
  "status": "pending_approval",
  "route": "manager_approval",
  "message": "Request queued for manager approval."
}
```

Invalid requests receive HTTP `400`, `status: "invalid_request"`, and an `errors` array.

## Project structure

```text
workflows/purchase-request-routing.json  Importable n8n workflow export
examples/manager-approval.json           Sample webhook payload
```

## Resume-ready summary

**Purchase Request Intake & Routing | n8n** — Built an n8n webhook automation to validate purchase requests, normalize incoming fields, route by configurable spend thresholds, and return structured success or validation responses. Packaged the workflow as an importable JSON export with sample payloads and local setup instructions.

## Next production steps

Connect the three routes to an approval system (for example, Gmail or Slack), persist requests and decisions in a system of record, and add duplicate-request handling, authentication, audit retention, and failure notifications. The current workflow is a runnable portfolio demo, not a production procurement system.
