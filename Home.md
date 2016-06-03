# QND OMS Management Pack quick start guide

There are currently two non upgrade compatible versions of the Management Pack:
- version 1.0.x.x has no dependencies to the official Azure MP, it implements its own discovery and authentication mechanism. More information on http://nocentdocent.wordpress.com
[Monitoring #MSOMS the other way around (#SCOM)](https://nocentdocent.wordpress.com/2015/07/03/monitoring-msoms-the-other-way-around-scom/) and [Version 1.x quick start guide](https://github.com/QuaeNocentDocent/OMS-ManagementPack/wiki/Version-1.x-quick-start)
- version 2.0.x.x is based on the official Azure MP [currently in preview](https://www.microsoft.com/en-us/download/details.aspx?id=50013), it leverages the authentication and main discovery mechanism and add more monitoring capabilities. A quick start guide is not ready yet, but you can import the management pack and it will start monitoring everything has been included with the Microsoft Azure Management Pack, from then on is monitor tuning through overrides. A guide is planned but doesn't have an ETA yet, anyone willing to help is welcome.

This is a suite of Management Packs aimed at monitoring OMS from Operations Manager. While in long run the plan is to use OMS as an alerting platform, the current de facto enterprise console is Operations Manager. This suite integrates OMS monitor into Operations Manager.

## Modules

**Operational Insights monitoring** - See [Documentation](https://github.com/QuaeNocentDocent/OMS-ManagementPack/wiki/Operational-Insights).

**Azure Automation monitoring** - see [Preview documentation](https://github.com/QuaeNocentDocent/OMS-ManagementPack/wiki/Azure-Automation-Monitoring)

**Azure Backup monitoring** - see [Azure backup](https://github.com/QuaeNocentDocent/OMS-ManagementPack/wiki/Azure-Backup)

