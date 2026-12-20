# My Nano AI — private multi-model image studio

This starter provides an admin-only Next.js image generation website. It supports text-to-image and image-to-image prompts using several Google Gemini image models.

## Enabled models
- `gemini-nano-banana-3` — Nano Banana 3
- `gemini-nano-banana-2.1` — Nano Banana 2.1
- `gemini-3.1-flash-image` — Nano Banana 2
- `gemini-3.1-flash-lite-image` — Nano Banana 2 Lite
- `gemini-3-pro-image` — Nano Banana Pro

Model availability, regions, quota and billing can change. Check Google's current model documentation before enabling a model in production.

## Setup
1. Install Node.js 20+ and Google Cloud CLI.
2. Create/select a Google Cloud project, enable Vertex AI API and billing.
3. Give your runtime identity the minimum Vertex AI permissions required to call models.
4. Authenticate locally:
   ```bash
   gcloud auth application-default login
   ```
5. Copy `.env.example` to `.env.local`.
6. Set `GOOGLE_CLOUD_PROJECT` and a long random `ADMIN_ACCESS_KEY`.
7. Install and run:
   ```bash
   npm install
   npm run dev
   ```
8. Open http://localhost:3000 and enter the admin key.

## Admin-only and unlimited policy
The generation endpoint checks `ADMIN_ACCESS_KEY` server-side. Only a person with this secret can call the generation API. There is no application-level generation count cap for the admin.

This does NOT mean free or literally unlimited generation. Google Cloud charges for model use, and model quotas, rate limits, capacity and account billing limits still apply. Set Google Cloud budget alerts and billing controls. Never put the key in public source code, client-side environment variables or Git.

On Vercel, set `GOOGLE_SERVICE_ACCOUNT_JSON` to the full contents of a dedicated Google Cloud service-account JSON key (encrypted as a Vercel environment variable). The API route writes it to `/tmp` with restrictive permissions so Google ADC can use it. For stronger production security, prefer Workload Identity Federation if your deployment setup supports it, rather than long-lived service-account keys. Never commit this JSON to GitHub.\n\nThe demo admin key is sent from the browser to the server over HTTPS. For a public deployment, prefer proper admin authentication (for example, Auth.js or a managed identity provider), session cookies with secure/httpOnly/sameSite settings, CSRF protection, and key rotation. Do not rely on a shared password field as the only production authentication mechanism.

## Production checklist
- Replace shared admin secret with proper authenticated admin account and secure sessions.
- Add rate/abuse protection to protect your cloud bill (admin-only is not a substitute).
- Set Google Cloud budget alerts and monitor usage.
- Add generation history and private object storage if needed.
- Add moderation, privacy policy, terms and image deletion controls.
- Never expose Google credentials or service-account JSON in frontend code.
- Verify each model's availability and price in your region.

## References
- https://docs.cloud.google.com/gemini/platform/models/google-models
- https://docs.cloud.google.com/gemini/platform/models/capabilities/image-generation
