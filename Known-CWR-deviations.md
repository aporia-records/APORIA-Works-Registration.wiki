# Known CWR deviations and work-arounds
One of the biggest challenges with the CWR specification is that everyone has developed their own proprietary implementation.  The result is that not every implementation conforms completely to the published specifications.

The following is a list of societies that have known deviations in their implementations of the CWR format:
***
#### BMI (021):
* BMI removes all trailing whitespace from every record in the CWR acknowlegement files they generate.  The work around is handled in cwr_lib.php by padding every record to its specified length before attempting to parse it.

#### CMRRA (088):
* `SPT` / `SWT` records: territory _exclusions_ are not properly accounted for, which can erroneously result in the transaction-level error message #14:  
`The total of collection shares exceeded 100% for a given right for a territory`  
The work around for this is to generate a society-specific CWR that only targets the society's collection territory.  APORIA Works Registration will do this for you automatically, if you set `$TISrewrite = true;` and specifying the target society/collection territories in the `$TISrewrite_rules` array, e.g.: `$TISrewrite_rules = array('88' => array('CA') );`
