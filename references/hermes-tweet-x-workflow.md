# Hermes Tweet X/Twitter Workflow

Use Hermes Tweet when a Web3 GTM task needs X/Twitter evidence, public signal
research, launch monitoring, or an approved account action.

## Setup

```bash
hermes plugins install Xquik-dev/hermes-tweet --enable
hermes tools list
```

Set `XQUIK_API_KEY` in the Hermes runtime environment for authenticated reads.
Keep `HERMES_TWEET_ENABLE_ACTIONS` unset unless the user explicitly approves an
account action workflow.

## Safe Workflow

1. Use `tweet_explore` to find the relevant endpoint.
2. Use `tweet_read` for public search, profile, reply, or trend checks.
3. Summarize the exact action, account, payload, and reason before `tweet_action`.
4. Do not guess endpoint paths or paste API keys into chat.

## Web3 Marketing Fits

- Monitor launch keywords, ticker mentions, or founder posts.
- Compare public positioning across X/Twitter accounts.
- Collect reply themes before revising messaging.
- Draft approved posts after the strategy is accepted.
