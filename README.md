<p align="center">
  <a href="https://technology-lifecycle.workstation360.net/"><img src="assets/azure-lifecycle-logo.svg" alt="Microsoft Azure Lifecycle Manager logo" width="128"></a>
</p>

# Technology Lifecycle

**A Workstation360 project** · [Live app](https://technology-lifecycle.workstation360.net/) · [LabTime](https://labtime.workstation360.net/) · [Linux-Flags](https://linux-flags.workstation360.net/)

`azure@d'Forge:~#`

**Microsoft Azure Lifecycle Manager: which Azure services are current, which are retiring, when support ends and what to move to.** A single-page web app covering more than 250 services.

> **Confirm a date on Microsoft's page before you plan around it.** This is an independent project, not made or endorsed by Microsoft. Most launch and preview dates haven't been checked.

## What it does

- **Dashboard:** totals, the next deadlines, services by category and risk distribution.
- **All services:** search, filter by category and sort by risk, end date or name.
- **Service details:** status, days left, replacement, migration steps and a link to Microsoft's page.
- **By end date and Timeline:** see what ends when, year by year.
- **Export CSV:** download the list you're looking at.

## Use it

- **Online:** [technology-lifecycle.workstation360.net](https://technology-lifecycle.workstation360.net/)
- **Offline:** download [`index.html`](index.html) and open it in a browser. Nothing to install or build.

## Guides

- [Overview](docs/azure-lifecycle-overview.md)
- [How to use it](docs/azure-lifecycle-how-to-use.md)
- [Interactive app](docs/azure-lifecycle-app.md)

## How it stays current

Every Monday at 12:17 UTC (6:17 AM Central, 7:17 AM in summer), LabTime's [weekly check](https://github.com/ws360/LabTime/actions/workflows/check-azure-updates.yml) reads Microsoft's Azure Updates feed. It updates the app when Microsoft gives an exact date for a whole service, and the update is then copied here. Notices that need a person are opened as an issue in LabTime.

## Where the app is maintained

> **Edit the app in LabTime, not here.** `index.html` and `docs/` are synced automatically from [LabTime](https://github.com/ws360/LabTime) by its [Sync Azure Lifecycle Manager to Technology Lifecycle](https://github.com/ws360/LabTime/actions/workflows/sync-lifecycle.yml) workflow, and changes made directly in this repo are overwritten on the next sync. This README is not synced.

The app's source in LabTime is `azure-lifecycle.html`, and its service list is [`azure-lifecycle/services.json`](https://github.com/ws360/LabTime/blob/main/azure-lifecycle/services.json).

This repo is published with GitHub Pages from the `main` branch, `/ (root)` folder.

## License

Code is under the [MIT License](LICENSES/MIT.txt). Guides are under [CC BY-NC 4.0](LICENSES/CC-BY-NC-4.0.txt): share them with credit, not commercially. Names, logos and most images are not licensed. Details: [LICENSE.md](LICENSE.md).

---

© Workstation360 (WS360) · [LabTime](https://labtime.workstation360.net/) · [Linux-Flags](https://linux-flags.workstation360.net/) · [Technology Lifecycle](https://technology-lifecycle.workstation360.net/)
