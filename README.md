# DMARC weekly summary for n8n

An n8n workflow that reads DMARC aggregate reports from a mailbox, parses them, groups the results by domain, and emails one weekly digest.

## What it does

1. **Weekly Schedule** runs the workflow, Monday 08:00 by default.
2. **Read DMARC Mailbox** reads a folder over IMAP and downloads the report attachments.
3. **Unzip Report** decompresses the first attachment, which is normally a `.zip` or `.gz` DMARC report.
4. **Report File to Text** exposes the decompressed file as a text field.
5. **Parse DMARC XML** parses the aggregate report.
6. **Group by Domain** totals messages, pass and fail counts, pass rate and the worst source IPs per domain, and builds one HTML digest. A message counts as passed when either DKIM or SPF passed in the report.
7. **Send Weekly Digest** sends that digest over SMTP.

## Requirements

- n8n 1.x, self-hosted or cloud
- An IMAP mailbox that receives DMARC aggregate reports
- SMTP credentials for the outgoing digest

## Import

1. Download `dmarc-weekly-summary.json`.
2. In n8n, open **Workflows**, then **Import from File**, and pick the file.
3. Fill in the fields below.
4. Activate the workflow.

## What you must fill in

| Node | Field | What to put there |
| --- | --- | --- |
| Read DMARC Mailbox | Credential | Your IMAP account |
| Read DMARC Mailbox | Mailbox | The folder the reports arrive in, `INBOX/DMARC` by default |
| Send Weekly Digest | Credential | Your SMTP account |
| Send Weekly Digest | From Email | Replacing `REPLACE_WITH_FROM_ADDRESS` |
| Send Weekly Digest | To Email | Replacing `REPLACE_WITH_DIGEST_RECIPIENT` |

Nothing runs end to end until those are set. No credentials, no sample data and no customer data are in this repository.

## What this workflow does not do

- It expects compressed reports, which is how DMARC aggregate reports normally arrive. If your reports come as plain `.xml`, remove the Unzip Report node.
- It reads the first attachment on each message only. A message carrying several reports needs a split step first.
- It reports what the DMARC reports say. It does not check DMARC alignment itself, and it does not test or change your DNS records.
- It does not alert per report, only the weekly digest, and it does not store history between runs.

## Where this comes from

This workflow is free to use. I build n8n workflows like this on Fiverr: [n8n automation workflows for IT and security teams](https://www.fiverr.com/cloudshift360/build-n8n-automation-workflows-for-your-it-and-security-team).
