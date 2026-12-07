# Cybersecurity Audit Checklist – Delta Meridian Bank

Information security course project: an interactive audit checklist for a **fictional** retail and commercial bank (Egypt / GCC), in English and Arabic.

Standards covered: PCI DSS v4.0.1, ISO/IEC 27001:2022, NIST CSF 2.0, NIST SP 800-53 Rev. 5.

## Run it

Download `index.html` and open it in a browser. There is nothing to install.

Audit answers and notes are saved only in your own browser. They are not shared through this repo. To share results, use **Export CSV** or **Print / Save as PDF** on the Action Plan tab.

## Checklist sections

| Code | Section | Items | Team member |
|---|---|---|---|
| IAM | Access Control & Identity Management | 8 | |
| NET | Network & Infrastructure Security | 6 | |
| DAT | Data Protection & Encryption | 7 | |
| VUL | Asset & Vulnerability Management | 7 | |
| IRC | Incident Response, Monitoring & Business Continuity | 6 | |
| VEN | Vendor & Supply Chain Risk | 6 | |

## How to contribute

1. Accept the repository invitation sent to your email.
2. Open `index.html` on GitHub and click the pencil icon.
3. Make your change, then click **Commit changes**.
4. Choose **Create a new branch** and open a pull request.
5. Ask a teammate to check it, then merge.

Commit from your own GitHub account so your work appears under your name.

## Where things are in `index.html`

| To change | Edit |
|---|---|
| A checklist item (English) | `ITEMS` |
| A checklist item (Arabic) | `AR_ITEMS` |
| A standard reference | `REF` (English) and `AR_REF` (Arabic) |
| Colors and layout | the `<style>` block |

Update the English and Arabic versions together, using the same item ID. Open the page in both languages before you merge.
