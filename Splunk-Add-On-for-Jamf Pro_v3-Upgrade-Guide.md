# Jamf Pro Add-on for Splunk — Changelog

---

## Version 3.0.0

Version 3 is a major release. The add-on has been migrated from the deprecated Splunk Add-on Builder (AOB) framework to the Universal Configuration Console (UCC) framework, and the Python runtime has been upgraded from 3.9 to 3.13. This is the prerequisite for Splunk Enterprise 10.2+ compatibility.


### Some Important Call-Outs

The add-on's input configuration screens have been re-designed for ease-of-use and to promote correct configuration. This required some refactoring of input attributes. 

When the new version runs for the first time, it will convert existing input definitions over to the new v3 format. Additionally, it will test the configuration for things like hostnames that can't be reached, incorrect API authentication usernames and passwords, and custom endpoints and advanced search names that don't exist. If any of these situations is encountered, the input will be disabled. This will save your Splunk server the effort of running inputs that cannot possibly run successfully. After installing the new version, open your inputs in the add-on's input editor to do a quick configuration test. If a test fails, the add-on will provide an explanation so you can fix your settings.  

⚠️ **Deprecation Notices**

Initial versions of the add-on were written many years ago. The capabilities of both Splunk and the Jamf Pro API, and the purposes for which users import data into Splunk have changed significantly. In order to bring the add-on into alignment with modern practices and needs, we urge you to make some changes in how you configure your Splunk inputs. 

***Objectives and Rational:*** 

- JSON events are more efficient and easier to use in Splunk than XML. 
- Data should be chunked into logical records rather than attempting to import every device attribute in a single complex blob that may be truncated when it exceeds Splunk's maximum record length. 
- Data synchronization should be incremental -- there is no value in importing unchanged data repeatedly. 
- Bulk data import methods should be employed rather than burdening both Splunk and Jamf Pro with one-device-at a time imports. 

**To those ends, support for the following will be removed in a future version of the add-on.** 

- Custom inputs targeting /JSSResources/computers
- Custom inputs targeting /JSSResources/mobiledevices
- Custom inputs targeting computer and mobile device advanced searches

To prepare for these changes, and to take immediate advantage of advanced capabilities, users are urged to switch to the dedicated Computer and Mobile Device input types available in the add-on. 

The timing of any feature removal will be based on your feedback and observations of how customers are using the add-on.  


### Splunk Version Compatibility

- Migrated from Splunk Add-on Builder (AOB) to the Universal Configuration Console (UCC) framework.
- Upgraded Python runtime from 3.9 to 3.13. All bundled packages are now resolved at build time against Python 3.13, replacing cp39 compiled extensions that could not load under Splunk Enterprise 10.2. 

### New Features

- **Account-driven credentials.** Jamf Pro URL, username/client ID, and password/secret are now configured once on a separate Account settings section and referenced by name from each input. Create, edit, and test accounts on the new **Configuration → Accounts** tab.

- **In-place upgrade from v2.12.x.** On first run after upgrade, the add-on automatically migrates each existing input into the new account-driven model. 

- **Test Credentials button** on the Account form. Probes the Jamf Pro instance with entered credentials and returns verified/invalid/error feedback before save. Enforces HTTPS and rejects private/reserved/metadata IP ranges (SSRF protection).

- **Explicit Authentication type dropdown** on the Account form (`API Client` or `Username + Password`). Replaces the 2.x convention of prefixing the username with `client:`; accounts upgraded from 2.x are auto-corrected on first run.

- **Test Endpoint button** on the Custom API Query input form. Probes the configured endpoint against stored credentials before save, so typos are caught at edit time rather than via silent post-save failure.

- `skip_unchanged` checkpointing on Computer and Mobile Device inputs. The add-on remembers each record's content hash between polls and suppresses events for records whose payload is byte-identical to the last fetched copy.

- **Unified input error reporting.** Every operator-actionable failure from any input writes an event to both the add-on's input log and a searchable `sourcetype=jamf:input:error` index event. Each event carries a `category` field — `config`, `auth`, `endpoint`, or `record` — for filtering and alerting.

- **Event time format** option on the Computer Inventory input: choose between time of import, last inventory update, or last contact time.

- **Auth Type column** in the Accounts table shows "API Client" or "User Account" at a glance.

- Daily polling (86400 seconds) is now the default interval for all three inputs.

### Security

- To guard against proxy-in-the-middle attacks, TLS certificate validation is now enforced on all connections to Jamf Pro. If your Jamf Pro server still uses a self-signed or private CA certificate, either update your Jamf Pro to use a publicly-trusted certificate or install your private certificate authority's trust chain in your Splunk server's CA-Cert store before upgrading.

### Bugs Fixed

- Many errors arising from incorrectly-configured inputs have been remediated. Error handling and logging have been modernized across the add-on. 
