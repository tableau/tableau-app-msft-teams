[![Tableau Supported](https://img.shields.io/badge/Support%20Level-Tableau%20Supported-53bd92.svg)](https://www.tableau.com/support-levels-it-and-developer-tools)
# Tableau App for Microsoft M365

![Header Image](/public/images/banner.png)

## Overview
The Tableau Cloud app for Microsoft M365 is an app in the MSFT Teams Marketplace that makes it easy to consume your content within Teams and Office.  Currently, the app is enabled as a [Teams app](https://learn.microsoft.com/en-us/microsoftteams/apps-in-teams#partner-apps-created-by-independent-app-developers) as well as an [Office addin](https://learn.microsoft.com/en-us/office/dev/add-ins/overview/office-add-ins).  It can be used from the below Microsoft Products:

* Microsoft Word
* Microsoft PowerPoint
* Microsoft Excel

Tableau Cloud users can also receive [Tableau Pulse](https://help.tableau.com/current/online/en-us/pulse_intro.htm) digests and alerts directly in Teams.  See [Pulse digests and alerts](HOW_TO_USE_TEAMS.md#pulse-digests-and-alerts) for details.

As the name implies, the version in the Teams Marketplace is only for Tableau Cloud.  It is also possible to use app with Tableau Server, by side-loading the app package from this repository.  Side-loading is required, because the app manifest needs to be updated to point to the customer's Tableau Server environment domains.  See the [Setup Guide](SETUP.md) for additional details.

This branch of the project allows customers to install just the Office addin, using the legacy XML manifest.

# Setup Guide

For instructions on how to setup the Tableau app, please see the [Setup Guide](SETUP.md) document.

# How to use the App

For instructions on how to use the Tableau app, see the below How To guide:

* [Microsoft Office](HOW_TO_USE_OFFICE.md)


## FAQ

For frequently asked questions, please see the [FAQ](FAQ.md) document.



## Release Notes
Check out the [release notes](/ReleaseNotes.md), for the details of each update.


