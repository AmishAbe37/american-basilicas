# Sign-in email templates (Supabase → Authentication → Emails → Templates)

| Template | Subject | Body |
|---|---|---|
| Magic Link | `Your American Basilicas sign-in link` | `magic-link.html` |
| Confirm signup | `Welcome to American Basilicas` | `confirm-signup.html` |

Paste each body into the template's **Source** view and save. They load the header logo from
`https://americanbasilicas.org/email/ombrellino-600.png`, so this branch must be live first.

`/bimi/logo.svg` is the sender logo for inboxes that support BIMI without a certificate (Yahoo, AOL, Fastmail).
DNS: TXT `default._bimi` = `v=BIMI1; l=https://americanbasilicas.org/bimi/logo.svg; a=;`
