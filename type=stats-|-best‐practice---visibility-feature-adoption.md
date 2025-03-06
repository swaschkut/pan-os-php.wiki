`pan-os-php type=stats location=any`

is in addition to display the amount of Rules and Objects configured, also a SecurityProfile Feature Adoption, comparable to Palo Alto Networks AIops or the former BPA [BestPractice Assesment].


![](https://github.com/swaschkut/pan-os-php/blob/develop_2-1-X/utils/api/v1/bp/pictureWIKI.png)



All these Values can be more or less requested and validate by your own:

- additional Debug argument
  - `pan-os-php type=stats location=any debugapi`
  - this will display more numbers about calculation


Firewall configuration:
- numbers are per VirtualSystem and then combined for a overall coverage. A Firewall does NOT have SecurityRules at Shared Level

Panorama configuration:
- number are per DeviceGroup and then combined for a overall coverage. A Panorama does have SecurityRules at Shared Level so also these must be checked.


for a better summary, please use the following pan-os-php command with the filter:
pan-os-php type=rule 

- these numbers itself can be checked with the following single pan-os-php commands:




//Security Rules
```bash
pan-os-php type=rule 'filter=(action is.allow)' ruletype=security location=any in=config.php
```
```bash
pan-os-php type=rule 'filter=(action is.allow) and (rule is.enabled)' ruletype=security location=any in=config.php
```
```bash
pan-os-php type=rule 'filter=(action is.allow) and (rule is.disabled)' ruletype=security location=any in=config.php
```
```bash
pan-os-php type=rule 'filter=(rule is.enabled)' ruletype=security location=any in=config.php
```
```bash
pan-os-php type=rule 'filter=!(action is.allow)' ruletype=security location=any in=config.php
```
```bash
pan-os-php type=rule 'filter=!(action is.allow) and (rule is.enabled)' ruletype=security location=any in=config.php
```


//Logging
```bash
pan-os-php type=rule 'filter=(rule is.enabled) and (log at.end)' ruletype=security location=any in=config.php
```
```bash
pan-os-php type=rule 'filter=(rule is.enabled) and (log at.end) and !(log at.start)' ruletype=security location=any in=config.php
```
//Log Forwarding Profiles
```bash
pan-os-php type=rule 'filter=(rule is.enabled) and (logprof is.set)' ruletype=security location=any in=config.php
```
//Wildfire Analysis Profiles
```bash
pan-os-php type=rule 'filter=(rule is.enabled) and (secprof has.from.query subquery1)' 'subquery1=(wf is.visibility)' ruletype=security location=any in=config.php
```
```bash
pan-os-php type=rule 'filter=(rule is.enabled) and (secprof has.from.query subquery1)' 'subquery1=(wf is.best-practice)' ruletype=security location=any in=config.php
```

//Zone Protection
```bash
pan-os-php type=rule 'filter=(rule is.enabled) and !(from is.any) and (from all.has.from.query subquery1)' 'subquery1=(zpp is.set)' ruletype=security location=any in=config.php
```

// App-ID
```bash
pan-os-php type=rule 'filter=(rule is.enabled) and !(app is.any)' ruletype=security location=any in=config.php
```

//User-ID
```bash
pan-os-php type=rule 'filter=(rule is.enabled) and !(user is.any)' ruletype=security location=any in=config.php
```

//Service/Port
```bash
pan-os-php type=rule 'filter=(rule is.enabled) and !(service is.any)' ruletype=security location=any in=config.php
```

//Antivirus Profiles
```bash
pan-os-php type=rule 'filter=(rule is.enabled) and (secprof has.from.query subquery1)' 'subquery1=(av is.visibility)' ruletype=security location=any in=config.php
```
```bash
pan-os-php type=rule 'filter=(rule is.enabled) and (secprof has.from.query subquery1)' 'subquery1=(av is.best-practice)' ruletype=security location=any in=config.php
```
//Anti-Spyware Profiles
```bash
pan-os-php type=rule 'filter=(rule is.enabled) and (secprof has.from.query subquery1)' 'subquery1=(as is.visibility)' ruletype=security location=any in=config.php
```
```bash
pan-os-php type=rule 'filter=(rule is.enabled) and (secprof has.from.query subquery1)' 'subquery1=(as is.best-practice)' ruletype=security location=any in=config.php
```
//Vulnerability Profiles
```bash
pan-os-php type=rule 'filter=(rule is.enabled) and (secprof has.from.query subquery1)' 'subquery1=(vp is.visibility)' ruletype=security location=any in=config.php
```
```bash
pan-os-php type=rule 'filter=(rule is.enabled) and (secprof has.from.query subquery1)' 'subquery1=(vp is.best-practice)' ruletype=security location=any in=config.php
```
//File Blocking Profiles
```bash
pan-os-php type=rule 'filter=(rule is.enabled) and (secprof has.from.query subquery1)' 'subquery1=(fb is.visibility)' ruletype=security location=any in=config.php
```
```bash
pan-os-php type=rule 'filter=(rule is.enabled) and (secprof has.from.query subquery1)' 'subquery1=(fb is.best-practice)' ruletype=security location=any in=config.php
```

//Data Filtering
```bash
pan-os-php type=rule 'filter=(rule is.enabled) and (secprof data-profile.is.set)' ruletype=security location=any in=config.php
```

//URL Filtering Profiles
```bash
pan-os-php type=rule 'filter=(rule is.enabled) and (secprof has.from.query subquery1)' 'subquery1=(url.site-access is.visibility)' ruletype=security location=any in=config.php
```
```bash
pan-os-php type=rule 'filter=(rule is.enabled) and (secprof has.from.query subquery1)' 'subquery1=(url.site-access is.best-practice)' ruletype=security location=any in=config.php
```
//Credential Theft Prevention
```bash
pan-os-php type=rule 'filter=(rule is.enabled) and (secprof has.from.query subquery1)' 'subquery1=(url.user-credential-detection is.visibility)' ruletype=security location=any in=config.php
```
```bash
pan-os-php type=rule 'filter=(rule is.enabled) and (secprof has.from.query subquery1)' 'subquery1=(url.user-credential-detection is.best-practice)' ruletype=security location=any in=config.php
```

//DNS Security
```bash
pan-os-php type=rule 'filter=(rule is.enabled) and (secprof has.from.query subquery1)' 'subquery1=(dns-security is.visibility)' ruletype=security location=any in=config.php
```
```bash
pan-os-php type=rule 'filter=(rule is.enabled) and (secprof has.from.query subquery1)' 'subquery1=(dns-security is.best-practice)' ruletype=security location=any in=config.php
```