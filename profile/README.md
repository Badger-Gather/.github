<picture><source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg"><img alt="Badger Gather — the GitHub organisation of Badger Gather LLC, with a badger sitting in a quiet meadow" src="assets/header-light.svg" width="100%"></picture>

**Badger Gather LLC** is a Wisconsin company. It holds the intellectual property in the websites and systems below — the public Badger Supports website, Connect, Badger SPILL, and the Apps Script fleet — and licenses them to the organisations that run them.

The company is separate from the organisations it serves. Badger Supports, the student-run peer support organisation at UW–Madison, runs the public website and Connect. SPILL is run by each campus that licenses it. The company holds the code and the rights; it does not run peer support.

## What the company holds

- **The public website** ([badgersupports.org](https://badgersupports.org)) — the pages a visitor reads and the forms they can send.
- **Connect** ([home.badgersupports.org](https://home.badgersupports.org)) — the Badger Supports members' intranet.
- **Badger SPILL** ([badgerspill.org](https://badgerspill.org)) — the confidential written peer-support service, licensed to campuses as managed single-tenant instances.
- **The Apps Script fleet** — the Google Apps Script projects that run beside the sites: mail queues, database backups, and record-keeping.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/trail-dark.svg"><img alt="" src="assets/trail-light.svg" width="100%"></picture>

## Repositories

| Repository | What it is |
| --- | --- |
| [badgersupports](https://github.com/Badger-Gather/badgersupports) | The public Badger Supports website at badgersupports.org — pages, forms, and the small API behind the forms |
| [bss-intranet](https://github.com/Badger-Gather/bss-intranet) | Connect, the Badger Supports members' intranet at home.badgersupports.org |
| [badger-spill](https://github.com/Badger-Gather/badger-spill) | Badger SPILL, the confidential written peer-support service at badgerspill.org, with its multi-campus centre console |
| [apps-script-fleet](https://github.com/Badger-Gather/apps-script-fleet) | The Google Apps Script projects that run beside the sites — mail, backups, and record-keeping |
| [estate-monitor](https://github.com/Badger-Gather/estate-monitor) | Watches the three sites and their timed jobs, and emails the owner when something stops working |
| [database-integrity](https://github.com/Badger-Gather/database-integrity) | The daily read-only integrity checks over the Connect, SPILL, and centre-console databases |
| [badger-db-backups](https://github.com/Badger-Gather/badger-db-backups) | The off-site home of the weekly database dumps for the three sites |
| [sinn-mac-backup](https://github.com/Badger-Gather/sinn-mac-backup) | Off-site backup of the Mac material that exists nowhere else and fits GitHub |
| [badgersupports-style-guide](https://github.com/Badger-Gather/badgersupports-style-guide) | Retired — the style guide moved into Connect, and this repository is archived |

## Licensing

SPILL is licensed to campuses by Badger Gather LLC: each campus runs its own instance, deployed centrally from the same tagged release of the one repository. Connect is licensed to organisations on the same model — one repository, one instance per organisation, customised in the portal and never by editing code per organisation.

## Who runs it

This organisation is run by Nicholas Sinn, who built the websites and systems above.
