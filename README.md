# post2all for n8n

[![npm](https://img.shields.io/npm/v/@post2all/n8n-nodes-post2all)](https://www.npmjs.com/package/@post2all/n8n-nodes-post2all)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE.md)

The official [n8n](https://n8n.io) community node for [post2all](https://www.post2all.com). Create, schedule, and publish social media posts to every connected account from one workflow, read post and account analytics, and start workflows when posts publish or fail.

It contains two nodes:

- **post2all**: posts, accounts, media, and profiles. Also usable as a tool by n8n AI agents.
- **post2all Trigger**: starts a workflow on post, account, and billing events from post2all webhooks.

## Installation

In n8n, open **Settings → Community Nodes → Install**, enter `@post2all/n8n-nodes-post2all`, and confirm. See the [n8n community nodes guide](https://docs.n8n.io/integrations/community-nodes/installation/) for details.

## Credentials

1. In post2all, open **Settings → API Keys** and create a key.
2. In n8n, add a **Post2all API** credential and paste the key. n8n checks it by listing your accounts.

| Field                  | Notes                                                            |
| ---------------------- | ---------------------------------------------------------------- |
| API Key                | Required. Sent as the `x-api-key` header.                        |
| Webhook Signing Secret | Only for the post2all Trigger. See [Trigger](#post2all-trigger). |
| Base URL               | Leave as `https://app.post2all.com/api/v1`.                      |

API requests are limited per workspace per minute and shared by all of its keys ([rate limits](https://www.post2all.com/docs/api-reference/authentication)). A limited request fails with the number of seconds to wait. To react to publishing results, use the Trigger instead of polling.

## post2all node

| Resource | Operations                                                                                                                       |
| -------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Post     | Create, Update, Get, Get Many, Get Analytics, Cancel, Retry, Delete, Delete Published, Retry First Comment, Cancel First Comment |
| Account  | Get, Get Many, Get Analytics, Get Post Analytics, Get Publishing Schema, Get Publishing Options, List Platforms, Disconnect      |
| Media    | Upload From URL, Upload From Binary                                                                                              |
| Profile  | Get Many                                                                                                                         |

Every operation can be limited to one profile of the workspace under **Options → Profile**. Accounts and posts can be picked from a searchable list or entered by ID. **Get** and **Get Many** return a simplified record by default; turn off **Simplify** for the full API response.

### Create a post

1. **Content**: the shared post text.
2. **Targets**: add one per account. Pick the account from the list; its platform is filled in for you. Put platform-specific values in **Settings (JSON)**, for example `{"caption": "LinkedIn copy"}` or `{"firstComment": "Link in the comments"}`.
3. **Media** (optional): a public HTTPS URL, an existing post2all media ID, or binary data from an earlier node. Add **Alt Text** for accessibility. On Instagram, **People Tags (JSON)** tags accounts, for example `[{"username": "post2all", "x": 0.5, "y": 0.4}]`; photos need `x` and `y` as 0-1 fractions of the image, while Reels and carousel videos take the username only.
4. **Delivery**: Draft, Publish Now, or Schedule. A scheduled time without an offset is read in the workflow's timezone.

The post type (text, image, video, or mixed) follows from the attached media.

To see what each account accepts, run **Account → Get Publishing Schema** with all the accounts you post to. It returns text and media limits, the available settings, and fixed choices such as YouTube visibility. Values that depend on the account, such as Discord channels or TikTok creator options, come from **Account → Get Publishing Options**. Unknown or invalid settings are rejected by post2all, and the node shows its error message.

**Retries never publish twice.** Every create request carries an idempotency key built from the workflow, execution, and item, so n8n's _Retry On Fail_ returns the original post instead of creating another. Set your own key under **Options → Idempotency Key** to deduplicate across executions.

### After publishing

- **Post → Get** returns each target's status and its post target ID.
- **Post → Retry** sends the failed targets again, now or at a new time.
- **Post → Delete Published** removes the live post from one platform, where the platform allows it.
- **Retry First Comment** and **Cancel First Comment** act on the first comment of one target.
- **Post → Get Analytics** and **Account → Get Analytics / Get Post Analytics** return engagement metrics.

## post2all Trigger

Starts a workflow on events such as **Post Completed**, **Post Failed**, **Post Target Published**, **Account Reconnect Required**, or **Billing Balance Low**.

1. Add the trigger, choose the events, and copy its **Production URL** (or **Test URL** while you build).
2. In post2all, open **Webhooks**, create an endpoint with that URL, and subscribe it to the same events.
3. Copy the signing secret, shown once, into the credential's **Webhook Signing Secret**.

The trigger checks every delivery's HMAC-SHA256 signature and timestamp before the workflow runs and answers `401` to anything that fails, including every delivery while the secret is empty. post2all delivers at least once, so repeated event IDs are skipped by default. Webhooks are available on every plan with API access ([webhooks documentation](https://www.post2all.com/docs/webhooks)).

## Example workflows

- **Blog to social**: RSS Feed Trigger → post2all (Post → Create) with Content `{{ $json.title }} {{ $json.link }}`, one target per account, and Delivery set to Schedule.
- **Failure alerts**: post2all Trigger (Post Failed, Post Partially Failed) → Slack or email with the post ID and error.
- **AI agent**: give an n8n AI Agent the post2all node as a tool so it can look up accounts, check the publishing schema, and draft posts.

## Compatibility

Built with n8n's node CLI against n8n 1.x (`n8nNodesApiVersion` 1). No runtime dependencies.

## Resources

- [post2all API documentation](https://www.post2all.com/docs/api-reference)
- [post2all webhooks](https://www.post2all.com/docs/webhooks)
- [n8n community nodes](https://docs.n8n.io/integrations/community-nodes/)
- Support: support@post2all.com

## Development

```bash
npm install
npm run lint
npm test        # builds, then runs the unit tests
npm run dev     # starts a local n8n with the node loaded
```

Releases are published from GitHub Actions with npm provenance: **Actions → Publish to npm → Run workflow**, optionally with a version bump such as `patch`.

## License

[MIT](LICENSE.md)
