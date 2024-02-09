interested in which Rules are NOT hit on all of your Firewalls managed via Panorama?

`pan-os-php type=rule 'actions=exporttoexcel:rules_last_hit_90days.html' location=any ruletype=security 'filter=(timestamp-last-hit.fast < -90 days)' in=api://PANORAMA-MGMT-IP` 

This task is reaching out to each Firewall, which is attached to a specific Device-Group (DG).
It is getting via PAN-OS API the **timestamp-last-hit** and calculate based on your custom filter: **'filter=(timestamp-last-hit.fast < - 90 days)'** the relevant Rule in place.


* Open the generated rules_last_hit_90days.html with your WebBrowser for your documentation.
* or use file ending **.xls** to directly open the spreadsheet with Excel


***

SIDE NODE

PHP version 7 can not handle;
**- 90 days**

please use:
**-90 days**

