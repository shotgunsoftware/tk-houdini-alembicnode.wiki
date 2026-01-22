> [!IMPORTANT]
> **Outdated information**
> As of 2025, we are no longer using this wiki page to store release notes of the components.
> Instead, we now ship our version with Github releases.
>
> Please go to the [release page](https://github.com/shotgunsoftware/tk-houdini-alembicnode/releases) of this repository for up-to-date information.
>
> This page is only kept for historical purposes.

---

Welcome to the release notes for this tk-houdini-alembicnode. Below you will find an overview of all the 
changes we did for each release. We try to be as detailed as possible and include all 
bugs we have fixed, features we have added and things that may have changed. If you have
questions about a particular release, don't hesitate to contact our support team!

# v0.6.0
**2024-Mar-26**

Rebranding component for Flow Production Tracking

# v0.5.2
**2023-Jan-5**

Rename Digital Asset to "ShotGrid Alembic".

# v0.5.1
**2021-Nov-30**

Replacing shotgunsoftware urls with Autodesk Knowledge Network and ShotGrid Developer Documentation pages.

# v0.5.0
**2021-Jun-10**

Rebranded to ShotGrid

# v0.4.1
**2020-Apr-14**

Updates the otl files for Houdini 18 so the node better matches the native Alembic node.

*Details:*

In Houdini 18 the sgtk Alembic node now more closely matches the native Alembic node. Node properties have been added or removed, and the layout of the node has been updated. When using the sgtk Alembic node in Houdini versions prior to 18, it will use the original otls that don't contain parameter updates.

# v0.4.0
**2020-Mar-24**

Adds support for Python 3.

# v0.3.1
**2018-July-25**

- Fixes a bug with converting to a standard Houdini alembic node.
- Fixes a bug with setting color values on node profiles. Color values now must be a list of rgb colors with values between 0.0 - 1.0.
- Fixes a bug where specifying settings for a profile in the app's configuration would cause it to error when creating a node.

# v0.3.0
**2017-Nov-08**

Adds API to support template based workflows for publish2

# v0.2.5
**2016-Mar-03**

Adds metrics logging

# v0.2.4
**2016-Jan-19**

Changed node label from SGTK Alembic to Shotgun Alembic

# v0.2.3
**2016-Jan-07**

Updated config docs.

# v0.2.2
**2016-Jan-07**

QA: Fixed issue where renaming node did not update output path

# v0.2.1
**2016-Jan-06**

OTL regenerated in preparation for release.

# v0.2.0
**2015-Dec-10**

Merged updates from Pixomondo, cleanup, refactor

# v0.1.1
Fixed app so that it will install with the current engine version.
- Note that this app is still going through QA and is yet to be officially released!

# v0.1.0
Initial release to the App Store.













