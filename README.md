# sub2api-grok-cli

Grok CLI OAuth compatibility patches for [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api).

This repository publishes the local source changes used to make Sub2API work better with Grok CLI / CLIProxyAPI-style OAuth accounts.

## Why not a full fork push?

Pushing a full Sub2API tree to a new GitHub repo is currently blocked by GitHub secret scanning, because upstream already contains hardcoded OAuth client constants in its source tree.  
This repo therefore ships **only our patch + modified files**, which you can apply on top of upstream.

## What changed

| Area | Change |
|---|---|
| Admin account test API | Accept both `model_id` and `model` |
| Grok OAuth account test | Default model is `grok-4.5` |
| Credentials import/update | Normalize CLIProxyAPI `expired` → `expires_at` |
| Request path | Forward optional `credentials.headers` as Grok CLI headers |
| Upstream 401 permanent | Mark account `error` + long temp-unschedulable |
| Upstream 403 | Temp-unschedulable 30m / 2h (not hard disable) |

## Files touched

```
backend/internal/handler/admin/account_handler.go
backend/internal/service/account.go
backend/internal/service/account_test_service.go
backend/internal/service/admin_account.go
backend/internal/service/grok_media.go
backend/internal/service/grok_quota_service.go
backend/internal/service/grok_token_provider.go
backend/internal/service/openai_gateway_cc_pipeline.go
backend/internal/service/openai_gateway_grok.go
backend/internal/service/openai_gateway_grok_test.go
```

## Apply the patch

```bash
git clone https://github.com/Wei-Shaw/sub2api.git
cd sub2api
git apply /path/to/sub2api-grok-cli/patches/0001-grok-cli-oauth-compat.patch
```

Or copy the modified files from `files/` over the same paths in upstream.

## License

Upstream Sub2API remains under its original license.  
This repository only contains derivative patch content for Grok CLI compatibility work.

---

> 👤 作者：涤生AGI | 🐙 github.com/dishenglee | 📡 公众号：涤生AGI
