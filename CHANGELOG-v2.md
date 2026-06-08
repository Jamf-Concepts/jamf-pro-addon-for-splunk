# Jamf Pro Add-on for Splunk — Changelog (Version 2 Series)



## Version 2.12.7

**Important note:** Please skip this version and upgrade to v3 if your Splunk will support Python 3.13. The v2 series of this add-on uses Splunk's deprecated "Add On Builder" framework. The v3 version uses the more modern UCC framework for better compatibility with future Splunk versions. The v3 release also includes many new ease-of-use features. Please see the v3 release notes document and upgrade guide for more information. 

- Version 2.12.7 includes no new features but solves a number of unhandled errors that could occur when an input is mis-configured. Please update to this version if you run a previous version in the v2 series but your Splunk environment has not yet been upgraded to support Python 3.13. 

---


## Version 2.12.6

- Resolved an issue where mobile device inventory section settings were not being respected.

---

## Version 2.12.5

**Bugs**
- Hardware was re-added as a required subject for JSS Computers.
- Addressed an issue where the `https://` portion of a Jamf Pro hostname could be mis-handled when using API Client auth.

**Compatibility**
- Updated the Splunk SDK Python package for Splunk v10 compatibility and removed Python v2-era packages.
- Added `[python]version = python3.9` to `app.conf` to ensure the add-on runs with Python 3.9 even if Splunk's default is set to an earlier version.

**Trivial**
- Added logging to help with troubleshooting.
- Updated wording of some field descriptions in the input configuration screen.

---

## Version 2.12.4

No changes to the add-on itself. Rebuild using Splunk Add-on Builder 4.5.0.

---

## Version 2.12.3

- Added support for API Client authentication. Prefix the username field with `client:` to indicate that the username is the client ID and the password is the client secret.
- Changed time calculations for authentication token expiration to use timezone-aware functions (`utcnow` is deprecated in Python 3.9+). Added buffer to avoid deadline overruns.
- Updated wording of some help text items in the input configuration screens.

---

## Version 2.12.2

- Updated bundled Python packages to versions compatible with Python 3.9 in current versions of Splunk.
