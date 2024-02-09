This is the first helper tool, introduced in 2015/2016, to quickly migrate over from Palo Alto Networks L3 SecurityRules to L7 appID adoption.

Customers with 100/1000 of SecurityRules are having problems to use other available Tools to migrate over,
because all of them are taking to much time and are mostly a manual approach.



more details are documented here:
https://github.com/PaloAltoNetworks/pan-os-php/blob/main/appid-toolbox/doc/AppID%20Toolbox%20-%20PAN-OS-PHP.pdf 

   - phase=p1-marker     [phase=phase1] [phase=rule-marker] 
   - phase=p2-generator  [phase=phase2] [phase=report-generator] 
   - phase=p3-cloner  [phase=phase3] [phase=rule-cloner] 
   - [phase=phase4] -- no script available; manual review task 
   - phase=p5-activation [phase=phase5] [phase=rule-activiation] 
   - phase=p6-cleaner    [phase=phase6] [phase=rule-cleaner] 