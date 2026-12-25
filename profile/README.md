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
| **[emails-help-js](https://github.com/Emails-help/emails-help-js)** | Resolve IMAP, SMTP and POP3 settings for any address or domain, and how certain the answer is. Zero runtime dependencies. Includes an MCP server for AI assistants (`io.github.Emails-help/emails-help-mcp` in the MCP Registry, also on [Glama](https://glama.ai/mcp/servers/Emails-help/emails-help-js)). &middot; [npm](https://www.npmjs.com/package/emails-help) |
| **[email-providers](https://github.com/Emails-help/email-providers)** | Verified IMAP, SMTP and autoconfig settings, each value cited to the provider's own docs. |
| **[smtp-bounce-codes](https://github.com/Emails-help/smtp-bounce-codes)** | SMTP reply and enhanced status codes, plus Gmail, Microsoft and Yahoo meanings. |
| **[email-dns-test-suite](https://github.com/Emails-help/email-dns-test-suite)** | RFC-based fixtures for SPF, DKIM, DMARC and MX checkers. |
| **[email-test-cases](https://github.com/Emails-help/email-test-cases)** | What an email tool should report in the cases that look alike. |
| **[mail-crashtest](https://github.com/Emails-help/mail-crashtest)** | Runs your mail code, in any language, against 43 kinds of broken SMTP, IMAP and POP3 servers and reports a leaked password, a false success or an endless wait. Command line tool and GitHub Action. &middot; [npm](https://www.npmjs.com/package/mail-crashtest) |
| **[mail-server-features](https://github.com/Emails-help/mail-server-features)** | What each provider's mail servers announce (OAuth, IDLE, size limits), checked every day. |
| **[email-settings-audit](https://github.com/Emails-help/email-settings-audit)** | GitHub Action and command line tool that checks the mail servers in a provider list: dead hostnames, port and encryption mismatches, blank hosts. |
| **[The dataset](https://emails.help/email-settings-dataset)** | Every provider on the site as one JSON file. Each value carries the page it was read from and the date it was last confirmed. CC BY 4.0. Archived on [Zenodo (DOI 10.5281/zenodo.24760735)](https://doi.org/10.5281/zenodo.24760735), [Hugging Face](https://huggingface.co/datasets/emailshelp/email-provider-settings) and [Software Heritage](https://archive.softwareheritage.org/browse/origin/?origin_url=https://github.com/Emails-help/email-providers), and listed in [awesome-opensource-email](https://github.com/Mindbaz/awesome-opensource-email). |
| **[Shutdown tracker](https://emails.help/email-provider-tracker)** | Email services that closed, moved or changed how apps connect, with dates and the provider's own announcement. [Atom feed](https://emails.help/email-provider-tracker/feed.xml). |
| **[DNS change simulator](https://emails.help/tools/email-dns-change-simulator)** | Test a DNS or provider change before you make it: where mail goes, which senders stop passing SPF, DKIM and DMARC, and how to roll back. Runs in your browser. |
| **Thunderbird ISPDB** | Settings verified here, contributed upstream, so Thunderbird configures those accounts without anyone visiting a website at all. |

## Fixes we have sent upstream

When settings that other projects ship are out of date, we report them with the provider's own documentation as evidence. The [Fix Index](https://emails.help/fix-index) has the current count for every project. A few that were accepted:

| Project | Accepted fixes |
| --- | --- |
| [GitLab](https://gitlab.com/gitlab-org/gitlab) | Ports [465 and 587 with the right TLS mode](https://gitlab.com/gitlab-org/omnibus-gitlab/-/merge_requests/10215), [Exchange Online IMAP](https://gitlab.com/gitlab-org/gitlab/-/merge_requests/278577), [Microsoft 365 SMTP AUTH scoped to one mailbox](https://gitlab.com/gitlab-org/gitlab/-/merge_requests/279377), [Helm chart IMAP over implicit TLS](https://gitlab.com/gitlab-org/charts/gitlab/-/merge_requests/5759), [mail_room Gmail app passwords](https://gitlab.com/gitlab-org/ruby/gems/gitlab-mail_room/-/merge_requests/86) |
| [Mailspring](https://github.com/Foundry376/Mailspring) | [19 presets whose servers no longer exist](https://github.com/Foundry376/Mailspring/pull/3106), [AT&T, Verizon and Japanese ISPs](https://github.com/Foundry376/Mailspring/pull/3184), [TLS for four presets](https://github.com/Foundry376/Mailspring/pull/3182), [CenturyTel, Qwest and Movistar](https://github.com/Foundry376/Mailspring/pull/3185) |
| [Thunderbird ISPDB](https://github.com/thunderbird/autoconfig) | [Closed services removed](https://github.com/thunderbird/autoconfig/pull/221), [q.com moved to myctl.net](https://github.com/thunderbird/autoconfig/pull/225), [converter crash](https://github.com/thunderbird/autoconfig/pull/226) |
| [nodemailer](https://github.com/nodemailer/nodemailer) | [Dead presets removed, GoDaddy on port 465](https://github.com/nodemailer/nodemailer/commit/4b0a14f), [BOL SMTP host](https://github.com/nodemailer/nodemailer/commit/2b1d82d0a8d9c7529b8966e4d9dfcaee8aa23f84) |
| [mailcow](https://github.com/mailcow/mailcow-dockerized) | [Autodiscover CardDAV port](https://github.com/mailcow/mailcow-dockerized/pull/7732), [SPF docs](https://github.com/mailcow/mailcow-dockerized-docs/pull/1010) |
| Others | [Quarkus](https://github.com/quarkusio/quarkus/pull/59507), [Resend](https://github.com/resend/resend-go/pull/206), [curl](https://github.com/curl/everything-curl/pull/662), [n8n](https://github.com/n8n-io/n8n-docs/pull/5970), [Mailgun](https://github.com/mailgun/mailgun-go/pull/569), [PHPMailer](https://github.com/PHPMailer/PHPMailer/pull/3399), [MailCore 2](https://github.com/MailCore/mailcore2/pull/2024), [FairEmail](https://github.com/M66B/FairEmail/commit/052893f93263b84a601ea338ee9db88f93eab8d0), [AWS SES examples](https://github.com/awsdocs/aws-doc-sdk-examples/pull/8298), [Apache KIE](https://github.com/apache/incubator-kie-examples/pull/2259), [imap_tools](https://github.com/ikvk/imap_tools/commit/21a631a193cad73dd90f74c4f86cc9efc29f3954), [mail-parser](https://github.com/SpamScope/mail-parser/pull/200), [Documenso](https://github.com/documenso/documenso/pull/3707) |

Every report, open or closed, with its status and the provider's own page as evidence, is at **[emails.help/upstream-fixes](https://emails.help/upstream-fixes)**. That page is checked against GitHub and GitLab automatically, so it stays current.

## Try it without installing anything

```bash
npx emails-help posteo.de
npx emails-help me@charter.net   # the undocumented case
npx emails-help yourcompany.com  # custom domains, matched on MX
```

Every result says **how** it was found and **how much the provider committed to**: `documented`, `undocumented`, or `inferred`.

## Found a setting that is wrong?

That is worth more to us than a new provider. Open an issue with the provider's own documentation page, and the value gets re-read against the source.

## The rules this work follows

- Every value comes from the provider's own documentation, and the page is cited beside it.
- Where a provider does not state something, we say so. The gap is never filled with a plausible value.
- Nothing is inferred from how a server happens to answer on a port.
- No affiliation with any provider, and no phone numbers, ever.

---

Built alongside **[emails.help](https://emails.help)**: independent email help, with the source beside every fact.
