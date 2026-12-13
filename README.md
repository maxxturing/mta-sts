# mta-sts

The MTA-STS policy for maxxturing.com, served by GitHub Pages at https://mta-sts.maxxturing.com/.well-known/mta-sts.txt.

MTA-STS tells other mail servers how to deliver email to maxxturing.com: only over an encrypted connection with a valid certificate, and only to the mail servers the policy lists (Zoho Mail: `mx.zoho.eu`, `mx2.zoho.eu`, `mx3.zoho.eu`). Mail servers learn that the policy exists from the `_mta-sts.maxxturing.com` TXT record, then fetch it from the address above.

The policy is in `testing` mode: mail servers that support MTA-STS check it and report problems, but still deliver email when a check fails. In `enforce` mode they would refuse to deliver instead, so switch only once the reports have shown no failures for a few weeks.

Mail servers that support TLS reporting send daily reports to tls-reports@maxxturing.com, as set by the `_smtp._tls.maxxturing.com` TXT record.

The site serves nothing but the policy, so https://mta-sts.maxxturing.com/ shows a 404. That is expected.

## Changing the policy

1. Edit `.well-known/mta-sts.txt` and push.
2. Change the `id` in the `_mta-sts.maxxturing.com` TXT record. The ids are the date and a counter, such as `20261201T1`. Mail servers keep a copy of the policy for up to `max_age` seconds (now 86400, which is 1 day), and fetch a new one sooner only if the `id` changes.

Keep `CNAME`, which gives the site its address, and `.nojekyll`: without it, GitHub Pages leaves out the `.well-known` folder, since Jekyll skips folders whose names start with a dot.
