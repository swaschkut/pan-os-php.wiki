how to update pan-os-php local installation to newest PANW dynamic updates:

**pan-os-php type=download-predefined in=api://{FW-MGMT-IP}**


filter for available PANW Threat ID:
**pan-os-php type=threat location=shared in={config-file.xml} 'filter=(name eq {THREAT-ID})'**

by part of CVE name:
**pan-os-php type=threat location=shared in={config-file.xml} 'filter=(cve contains 2024-3300)'**