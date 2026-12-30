<p align="center"><img src="images/banner-en.png" alt="HiTechCloud Software Licenses for HostBill"></p>

# HiTechCloud Software Licenses for HostBill: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

Software Licenses from HiTechCloud, sold and managed inside HostBill.

Download: [PowerPoint](hitechcloud-hostbill-licenses-en.pptx) · [PDF](hitechcloud-hostbill-licenses-en.pdf)

## Control panel and OS licenses beside your servers

| Before | With this project |
| --- | --- |
| License keys are bought one by one and copied into emails | Create places the order and pays it from your credit |
| A failed payment can turn into a second order | Running Create again only pays the open invoice |
| Customers email support to find their license key again | The customer opens the license key on the service page |

## What the HostBill module does

<img src="images/features-en.png" alt="Automatic ordering; License key on request; License status; Renewal; Clear suspension; Protected actions">

## From paid invoice to an active license

<img src="images/flow-en.png" alt="Account activated → Order sent → Credit payment → License active">

## Files and required plugin

| Part | What it does |
| --- | --- |
| class.hitechcloud_licenses.php | Hosting module: lifecycle functions and product options |
| lib/LicensesGroup.php | Actions and product keywords of this group |
| user/ + templates/clientarea/ | Controller and template of the HiTechCloud widget on the service page |
| hitechcloud-hostbill-core | Required plugin: credentials, HTTP client, product import, cron sync, API log |

## Install on HostBill

1. Install and configure hitechcloud-hostbill-core
2. Unzip into the HostBill root and activate hitechcloud_licenses
3. Add an App connection and run Test connection
4. Import the products of this group from the core plugin

```bash
unzip hitechcloud-hostbill-licenses-<version>.zip \
  -d /path/to/hostbill

# Settings > Modules > Hosting Modules
#   activate hitechcloud_licenses
# Settings > Apps > add connection
#   host: ote.hitechcloud.vn (test)
#   password: API token (empty = core token)
```

## Check these before you sell

- **Core plugin required.** Install hitechcloud-hostbill-core first: HostBill on PHP 8.1 to 8.4
- **Terminate is a request.** Cancellation goes out for end of period or immediately and is reported as a request
- **No admin action buttons yet.** Service actions are in the client widget. The admin account page shows the link to the service only
- **No suspend in the API.** The HiTechCloud service keeps running and stays billed to you, even when HostBill shows it as suspended

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](hitechcloud-hostbill-licenses-en.pdf)
