

**pan-os-php type=rule-merger help**


***

` - additionalMatch=[tag,secprof,user,urlcategory,target,logsetting,schedule]`
     `add additional matching criteria`

 `- Location=sub1`
     `specify if you want to limit your query to a VSYS/DG. By default location=shared for Panorama, =vsys1 for PANOS. ie: location=any or location=vsys2,vsys1`

 `- mergeAdjacentOnly=[yes|no|true|false]`
     `merge only rules that are adjacent to each other`

 `- mergeDenyRules=[yes|no|true|false]`
     `deny rules wont be merged`

 `- Method=method1`
     `rules will be merged if they match given a specific method, available methods are: matchFromToSrcDstApp, matchFromToSrcDstSvc, matchFromToSrcSvcApp, matchFromToDstSvcApp, matchFromSrcDstSvcApp, matchToSrcDstSvcApp, matchToDstSvcApp, matchFromSrcSvcApp, identical`



 `- panoramaPostRules`
     `when using panorama, select post-rulebase for merging`

 `- panoramaPreRules`
     `when using panorama, select pre-rulebase for merging `

 `- stopMergingIfDenySeen=[yes|no|true|false]`
     `deny rules wont be merged`

### Firewall command example:
`pan-os-php type=rule-merger method=matchFromToSrcDstApp location=vsys1 in=input.xml out=output.xml`

### Panorama command example:
`pan-os-php type=rule-merger method=matchFromToSrcDstApp location={DG-NAME} panoramaPreRules in=input.xml out=output.xml`


### matching methods:
* matchFromToSrcDstApp
   - matching rules if From/To zones are identical; and Src/Dst address are identical; and if App-id are identical
   - SERVICE must be differ
* matchFromToSrcDstSvc
   - App-ID
* matchFromToSrcSvcApp
   - DST IPs
* matchFromToDstSvcApp
   - SRC IPs
* matchFromSrcDstSvcApp
   - TO zones
* matchToSrcDstSvcApp
   - FROM zones
* matchToDstSvcApp
   - FROM zones / SRC IPs
* matchFromSrcSvcApp
   - TO zones / DST IPs
* identical
   - no DIFF

### additional matching if needed:
additionalMatch=[tag,secprof,user,urlcategory,target,logsetting,schedule]
   - extend matching, so that only rules with same TAG are picked for matching


It is not yet possible to merge Panorama Rules which belong to a different Device-Group; it is also not possible to merge pre-/post-rules of same Device-Group.
Not yet [20240919] means, there is something in the pipeline.