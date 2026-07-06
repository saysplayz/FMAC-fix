# TradeLog Pro — error-handling fixes

Drop these files into your project at the same paths (they overwrite existing
files except for two new ones). Verified against your codebase with a clean
`tsc --noEmit`, `eslint`, and `next build`.

## What changed

**The root cause of both bugs:** `.env.local` is in `.gitignore`, so your
real Supabase and MetaApi credentials never reach Netlify (or Vercel). The
old code quietly fell back to a fake `https://placeholder.supabase.co` URL
when env vars were missing, which is what produced "fetch failed."

**This does not replace setting the environment variables on your host** —
you still need to add `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`,
`NEXT_PUBLIC_SITE_URL`, and `METAAPI_TOKEN` in your hosting provider's
dashboard and redeploy. What these files do is make the *symptom* clear and
recoverable instead of a cryptic crash, so if it ever happens again (wrong
var name, a var didn't save, etc.) you'll get an actionable message instead
of "fetch failed."

### New files
- `src/lib/supabase/errors.ts` — a `SupabaseConfigError` class shared by both
  the server and browser Supabase clients.
- `src/lib/api-auth.ts` — a `requireApiUser()` helper that replaces the
  repeated "get client → get user → check signed in" boilerplate in every API
  route, and turns a missing-config error into a clean `503` JSON response
  instead of an uncaught exception.

### Modified files
- `src/lib/supabase/server.ts` / `client.ts` — throw `SupabaseConfigError`
  immediately when env vars are missing, instead of silently using a fake
  placeholder URL.
- `src/app/auth/actions.ts` — `login`, `signup`, `sendMagicLink`, and
  `requestPasswordReset` now catch that error and return a friendly form
  message ("This app isn't fully configured yet…") instead of crashing.
  `signOut` also won't get stuck if Supabase is unreachable.
- `src/app/auth/confirm/route.ts` — falls back to the existing
  "link expired" redirect instead of crashing if Supabase isn't configured.
- `src/app/api/broker/{connect,disconnect,sync,status}/route.ts` and
  `src/app/api/ai/route.ts` — now use `requireApiUser()`. `status/route.ts`
  additionally wraps its MetaApi call in try/catch, since it was previously
  the one broker route that could throw an uncaught error straight to a
  generic 500 if MetaApi's API call failed for any reason (bad token, account
  issue, network blip).

## About MetaApi "not working"

Your MetaApi integration code is correct — it matches the SDK's actual types
exactly, and the token in your `.env.local` is valid and not expired. The
likely explanation is the same root cause as the login bug: `METAAPI_TOKEN`
never reached your deployed environment, so `isDemoMode()` stays `true` and
the app quietly serves simulated demo trades instead of connecting to your
real broker. Check Settings on your live site for the purple "Demo Mode"
banner — if you see it, adding `METAAPI_TOKEN` to your host's environment
variables and redeploying should be all that's needed.
