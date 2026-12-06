# emails.help

**Email server settings you can check.**

Every list of IMAP and SMTP settings prints a host and a port. None of them tell you which values the provider actually published, and which the author worked out.

Spectrum makes the difference concrete. Its support article gives outgoing port 587 with "SSL: On", and never says whether that means STARTTLS or implicit TLS. Every tool that prints a value there is printing a guess you cannot tell apart from a fact.

We publish this instead:

```json
"smtp": {
  "host": "mobile.charter.net",
  "port": 587,
  "security": null,
  "security_documented": false
}
```

`null` is not missing data. It is the answer: **the provider does not say.**

## What is here

| | |
| --- | --- |
| **[emails-help-js](https://github.com/emails-help/emails-help-js)** | Resolve IMAP and SMTP settings for any address or domain, and how certain the answer is. Zero runtime dependencies. &middot; [npm](https://www.npmjs.com/package/emails-help) |
| **[email-providers](https://github.com/Emails-help/email-providers)** | Verified IMAP, SMTP and autoconfig settings, each value cited to the provider's own docs. |
| **[smtp-bounce-codes](https://github.com/Emails-help/smtp-bounce-codes)** | SMTP reply and enhanced status codes, plus Gmail, Microsoft and Yahoo meanings. |
| **[email-dns-test-suite](https://github.com/Emails-help/email-dns-test-suite)** | RFC-based fixtures for SPF, DKIM, DMARC and MX checkers. |
| **[email-test-cases](https://github.com/Emails-help/email-test-cases)** | What an email tool should report in the cases that look alike. |
| **[The dataset](https://emails.help/email-settings-dataset)** | Every provider on the site as one JSON file. Each value carries the page it was read from and the date it was last confirmed. CC BY 4.0. Archived on [Zenodo (DOI 10.5281/zenodo.24760735)](https://doi.org/10.5281/zenodo.24760735), [Hugging Face](https://huggingface.co/datasets/emailshelp/email-provider-settings) and [Software Heritage](https://archive.softwareheritage.org/browse/origin/?origin_url=https://github.com/Emails-help/email-providers), and listed in [awesome-opensource-email](https://github.com/Mindbaz/awesome-opensource-email). |
| **[Shutdown tracker](https://emails.help/email-provider-tracker)** | Email services that closed, moved or changed how apps connect, with dates and the provider's own announcement. [Atom feed](https://emails.help/email-provider-tracker/feed.xml). |
| **Thunderbird ISPDB** | Settings verified here, contributed upstream, so Thunderbird configures those accounts without anyone visiting a website at all. |

## Fixes we have sent upstream

When settings that other projects ship are out of date, we report them with the provider's own documentation as evidence.

| Project | Change | Status |
| --- | --- | --- |
| [nodemailer](https://github.com/nodemailer/nodemailer) | Remove the Tutanota, OpenMailBox and Zimbra presets, whose SMTP hosts do not exist | [Accepted](https://github.com/nodemailer/nodemailer/commit/1054218) |
| [nodemailer](https://github.com/nodemailer/nodemailer) | GoDaddy preset: port 465 with TLS instead of plain port 25 | [Accepted](https://github.com/nodemailer/nodemailer/commit/4b0a14f) |
| [PHPMailer](https://github.com/PHPMailer/PHPMailer) | Gmail example: Gmail already saves a Sent copy, and the port is 465 | [Accepted](https://github.com/PHPMailer/PHPMailer/pull/3399) |
| [FairEmail](https://github.com/M66B/FairEmail) | cox.net moved to Yahoo's servers | [Accepted](https://github.com/M66B/FairEmail/commit/052893f93263b84a601ea338ee9db88f93eab8d0) |
| [nodemailer](https://github.com/nodemailer/nodemailer) | BOL preset: the SMTP host is smtps.bol.com.br; smtp.bol.com.br does not exist | [Accepted](https://github.com/nodemailer/nodemailer/commit/2b1d82d0a8d9c7529b8966e4d9dfcaee8aa23f84) |
| [Mailspring](https://github.com/Foundry376/Mailspring) | 19 built-in provider presets pointed at mail servers that no longer exist: removed, cox.net sent to Yahoo, Email.it IMAP host fixed | [Accepted](https://github.com/Foundry376/Mailspring/pull/3106) |
| [Thunderbird ISPDB](https://github.com/thunderbird/autoconfig) | Remove goo.jp, pdx.edu and studenti.univr.it, whose servers no longer exist | Accepted: [#221](https://github.com/thunderbird/autoconfig/pull/221), [#222](https://github.com/thunderbird/autoconfig/pull/222), [#223](https://github.com/thunderbird/autoconfig/pull/223) |
| [Thunderbird ISPDB](https://github.com/thunderbird/autoconfig) | Remove q.com: CenturyLink moved these mailboxes to myctl.net | [Under review](https://github.com/thunderbird/autoconfig/pull/225) |
| [Thunderbird ISPDB](https://github.com/thunderbird/autoconfig) | Add Windstream | [Under review](https://github.com/thunderbird/autoconfig/pull/219) |
| [Thunderbird ISPDB](https://github.com/thunderbird/autoconfig) | `convert.py` exits 1 with a TypeError after printing a valid config when no output directory is given | [Under review](https://github.com/thunderbird/autoconfig/pull/226) |
| [MailCore 2](https://github.com/MailCore/mailcore2) | Remove the Openmailbox provider, whose servers no longer exist | [Under review](https://github.com/MailCore/mailcore2/pull/2024) |
| [aiosmtpd](https://github.com/aio-libs/aiosmtpd) | Reset the transaction when DATA is rejected in strict ASCII mode | [Under review](https://github.com/aio-libs/aiosmtpd/pull/657) |
| [Twilio SendGrid Python](https://github.com/sendgrid/sendgrid-python) | `Personalization.add_email(From(...))` made `send()` fail with a JSON serialization error | [Under review](https://github.com/sendgrid/sendgrid-python/pull/1138) |
| [AWS SDK examples](https://github.com/awsdocs/aws-doc-sdk-examples) | SES SMTP credential generator: Regions that match the SES SMTP endpoints | [Under review](https://github.com/awsdocs/aws-doc-sdk-examples/pull/8278) |
| [GitLab Omnibus](https://gitlab.com/gitlab-org/omnibus-gitlab) | SMTP docs: personal Outlook.com no longer accepts password sign-in over SMTP, so the example is replaced with a note | [Under review](https://gitlab.com/gitlab-org/omnibus-gitlab/-/merge_requests/10214) |
| [GitLab Omnibus](https://gitlab.com/gitlab-org/omnibus-gitlab) | SMTP examples paired port 465 with STARTTLS; moved to port 587 | [Under review](https://gitlab.com/gitlab-org/omnibus-gitlab/-/merge_requests/10215) |
| [curl](https://github.com/curl/everything-curl) | Everything curl book: the sending server looks up MX records, not the mail client | [Under review](https://github.com/curl/everything-curl/pull/662) |
| [EmailValidator](https://github.com/egulias/EmailValidator) | DNS check: the address's own domain decides before its parents, so a Null MX is respected | [Under review](https://github.com/egulias/EmailValidator/pull/431) |
| [Resend skills](https://github.com/resend/resend-skills) | Python examples: idempotency key goes in `options` | [Under review](https://github.com/resend/resend-skills/pull/182) |
| [Microsoft Graph JS SDK](https://github.com/microsoftgraph/msgraph-sdk-javascript) | Large-upload resume sends a short body from the wrong offset | [Reported](https://github.com/microsoftgraph/msgraph-sdk-javascript/issues/2045) |
| [imap_tools](https://github.com/ikvk/imap_tools) | `delete()` also expunges other messages already marked `\Deleted` | [Reported](https://github.com/ikvk/imap_tools/issues/278) |
| [Brevo Python SDK](https://github.com/getbrevo/brevo-python) | HTTP 429 raised as a generic error instead of the documented one | [Reported](https://github.com/getbrevo/brevo-python/issues/44) |
| [Apps Script samples](https://github.com/googleworkspace/apps-script-samples) | Mail merge can pick the wrong draft when subjects repeat | [Reported](https://github.com/googleworkspace/apps-script-samples/issues/666) |

The full list, including documentation corrections sent to email providers, is at **[emails.help/upstream-fixes](https://emails.help/upstream-fixes)**.

## Try it without installing anything

```bash
npx emails-help posteo.de
npx emails-help me@charter.net     # the undocumented case
npx emails-help yourcompany.com    # custom domains, matched on MX
```

Every result says **how** it was found and **how much the provider committed to** — `documented`, `undocumented`, or `inferred`.

## Found a setting that is wrong?

That is worth more to us than a new provider. Open an issue with the provider's own documentation page, and the value gets re-read against the source.

## The rules this work follows

- Every value comes from the provider's own documentation, and the page is cited beside it.
- Where a provider does not state something, we say so. The gap is never filled with a plausible value.
- Nothing is inferred from how a server happens to answer on a port.
- No affiliation with any provider, and no phone numbers, ever.

---

Built alongside **[emails.help](https://emails.help)** — independent email help, with the source beside every fact.
