# Privacy Policy — Wealth Spring

_Last updated: 22 April 2026_

Wealth Spring ("the App", "we", "our") is developed and operated by the developer listed in the Google Play listing. This Privacy Policy explains what information the App collects, how it is used, and the choices you have.

By using the App you agree to this policy.

## 1. Information we collect

### 1.1 Account information
When you sign up, we collect:
- **Email address** — used to identify your account and send password-reset links
- **Display name** — shown inside your own app only
- **Password** — stored as an industry-standard salted hash (bcrypt via Supabase Auth). We never see or store your plaintext password.

### 1.2 Financial data you enter
All entries you create inside the App — transactions, goals, budgets, investments, loans, lendings, custom categories, preferences, net-worth history — are stored in a Supabase-hosted PostgreSQL database associated with your account.

This data is **visible only to you**, protected by Row-Level Security policies that bind every row to your user ID.

### 1.3 Automatically collected
- Basic device information (model, OS version) may be visible to Google Play Services for crash reports. We do not maintain our own analytics.

## 2. How we use your information

- To authenticate you when signing in
- To sync your financial data across your devices
- To send password-reset emails when you request them
- For no other purpose

We do **not**:
- Sell or rent your data to anyone
- Share your data with advertisers
- Use your data for machine learning or AI training
- Embed third-party analytics trackers

## 3. Permissions the App requests

| Permission | Why |
|------------|-----|
| Internet | To sync data with Supabase |
| POST_NOTIFICATIONS | To remind you about recurring bills (optional) |
| USE_BIOMETRIC / USE_FINGERPRINT | To unlock the app with fingerprint/face (optional) |

## 4. Data retention and deletion

Your data stays in your account for as long as you keep it. You can:
- **Delete individual entries** at any time from within the App
- **Export a backup** to a JSON file from Settings → Data & Export
- **Request full account deletion** by emailing the developer (address on the Play Store listing). Your account and all associated rows will be removed within 30 days.

## 5. Security

- Data is transmitted over TLS (HTTPS) between the App and Supabase servers
- Passwords are hashed server-side with bcrypt and never stored in plaintext
- Row-Level Security in the database ensures users can only read/write their own rows
- Optional biometric lock protects the App on your device

## 6. Children

The App is intended for users aged 18 and older. It does not knowingly collect data from children under 13.

## 7. Third-party services

- **Supabase Inc.** (supabase.com) — handles database and authentication. Their privacy policy: https://supabase.com/privacy
- **Google Play Services** — distribution and crash reports per Google's Play Store policies.

No other third parties receive your data.

## 8. Changes to this policy

If we make material changes, we will update the "Last updated" date at the top of this document and, where practical, notify you in-app before the change takes effect.

## 9. Contact

Questions about this policy or your data? Contact the developer email listed on the Wealth Spring Google Play listing.
