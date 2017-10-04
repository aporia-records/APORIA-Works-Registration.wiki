# Known CWR deviations and work-arounds
One of the biggest challenges with the CWR specification is that everyone has developed their own proprietary implementation.  The result is that not every implementation conforms completely to the published specifications.

The following is a list of societies that have known deviations in their implementations of the CWR format:
***
#### BMI (021):
* BMI removes all trailing whitespace from every record in the CWR acknowlegement files they generate.  The work around is handled in cwr_lib.php by padding every record to its specified length before attempting to parse it.

#### BMI (021) and CMRRA (088):
* `SPT` / `SWT` records: the TIS territory _exclusions_ indicator is ignored, which can erroneously result in the transaction-level error message #14:  
`The total of collection shares exceeded 100% for a given right for a territory`  
Although it is not explicitly part of the CWR Function Specifications, these societies expect the collection values in an _excluded_ territory to be zero.  It appears that instead of actually removing the territory from the combined SPT territory, they are merely setting the collection values to whatever is specified in the SPT record.  The result is that if the collection value in an excluded record is the same as an included record, the total value will exceed 100%, regardless of where the excluded territory is in the TIS hierarchy.