## ⚠️ Please Note

Users upgrading from version 2 to version 3 of the Jamf Pro Add-on for Splunk should review the important notices included in the [change log document](CHANGELOG.md) prior to installation. 


# Jamf Pro Add-on for Splunk

Bring your Jamf Pro data into Splunk. This add-on polls Jamf Pro on a schedule so you can build dashboards, write alerts, and correlate Apple device data with the rest of your Splunk environment.

## Requirements

- The Add-on requires Python 3.13 as available in Splunk Enterprise 10.2+ or Splunk Cloud (Victoria). 
- Network access to your Jamf Pro server
- API credentials configured in Jamf Pro

## Configuring API Credentials

- The Jamf Pro API supports either username/password or API Client ID and Secret authentication. API Clients are generally preferred for server-to-server integrations because they support roll-based access controls and generate complex passwords. 
- Whichever authentication mechanism is used, configure only the least-possible permissions. **Never grant anything other than READ access to the Jamf Pro add-on for Splunk.** The specific objects you permit will depend on the endpoints you configure for your inputs. 
 - The computers input type requires `Read Computers`
 - The mobile devices input type requires `Read Mobile Devices`
 - Computer advanced search inputs require `Read - Advanced Computer Searches`
 - Mobile Device advanced search inputs require `Read - Advanced Mobile Device Searches`
 - Requirements for custom endpoint input types vary by endpoint and are documented on [Jamf's developer site](https://developer.jamf.com/jamf-pro/docs/classic-api-minimum-required-privileges-and-endpoint-mapping). 



## Installation

Search for **Jamf Pro Add-on** in Splunk's app browser, or download the latest release from Splunkbase and extract it to `$SPLUNK_HOME/etc/apps/`.

## Configuring Splunk Inputs

1. Open the add-on and go to the **Configuration** tab.
2. Click **Add** to create an account — enter your Jamf Pro URL and credentials. 
3. Click **Test Credentials** to confirm the connection before saving.
4. Go to the **Inputs** tab and create one or more inputs:
   - **Computer Inventory** — macOS device records (hardware, software, security, extension attributes)
   - **Mobile Device Inventory** — iPhone, iPad, and Apple TV records
   - **Custom API Query** — any Classic API endpoint, or a saved Advanced Search
5. Choose an index and a polling interval (default: daily).

Events start arriving on the next poll. Search with `sourcetype=jssUapiComputer:*` for computers or `sourcetype=jamfMobileDevice:*` for mobile devices.

> **Note:** If you currently use a custom API query input to poll `/JSSResource/computers` or `/JSSResource/mobiledevices`, disable them and switch to the dedicated input type for the device type. These newer inputs support json which is easier and more efficient to use than XML data supplied by Jamf Pro's Classic API. Pagination support in the newer Jamf Pro API greatly reduces the workload for your Splunk and Jamf Pro instances. Please be aware of the [deprecation of the Classic API's Computer endpoint](https://developer.jamf.com/jamf-pro/docs/deprecation-of-classic-api-computer-inventory-endpoints).


## Troubleshooting

If an input isn't producing events, search for errors first:

```
index=<your_index> sourcetype=jamf:input:error
| stats count by category, stanza
```

The `category` field tells you what kind of problem occurred: `config` (misconfiguration to fix in the UI), `auth` (credentials rejected by Jamf Pro), `endpoint` (a specific API path failed), or `record` (one device couldn't be processed).

Common issues:

- **Test Credentials returns "Not Found" or "Error"** — verify the Jamf Pro URL uses `https://` and is reachable from the Splunk host. Most Jamf Pro instances run on TCP port 443 (HTTPS).
- **Zero events, no errors** — check that the Jamf Pro account has the required API privileges (use the **?** modal on the Account form).
- **Inputs not running** — confirm the index exists and the input is enabled.

## Documentation

- [Changelog](CHANGELOG.md)
- [Troubleshooting](documentation/troubleshooting.md)
- [Migration Guide (v3.0.0)](documentation/3.0.0-migration-guide.md)

## Support

Please [open an issue on GitHub](https://github.com/Jamf-Concepts/jamf-pro-addon-for-splunk/issues), or ask in the [#splunk channel on MacAdmins Slack](https://macadmins.slack.com).
