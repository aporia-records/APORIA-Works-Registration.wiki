# IPI Name Numbers
IPI Name Numbers are 11-digit strings, in which the right-most two characters are a modulo-101 checksum.
### IPI Name Number checksum calculation:
```
function is_valid_ipi_name($ipi_name_number)
{
	$ipi_name_number = sprintf("%011d", $ipi_name_number);
	if(strlen($ipi_name_number) != 11 || !preg_match("/[0-9]{11}/", $ipi_name_number)) return(false);

	$digits = str_split($ipi_name_number);

	$sum = 0;
	$weight = 10;

	for ($i = 0; $i < 9; $i++)
	{
		$sum += ($weight * intval($digits[$i]));
		$weight--;
	}

	$checkSum = $sum % 101;

	if ($checkSum == 1) $checkSum = 0;	// 101-1 = 100, so shift this to '00'
	if ($checkSum != 0) $checkSum = 101 - $checkSum;

	return(substr($ipi_name_number, -2, 2) === sprintf("%02d", $checkSum) ? true : false);
}
```

# ISWC and IPI Base Numbers
The algorithm for calculating the check digit in both ISWCs and IPI Base Numbers can be found in the following document:  
[ISO/TC 46/SC 9 N 268](http://www.lac-bac.gc.ca/iso/tc46sc9/docs/sc9n268.pdf), pp 13-14
  
- For ISWCs, the 'T' in the first position is given a value of 1.  
- For IPI Base Numbers, the 'I' in the first position is given a value of 2.

### ISWC check-digit calculation:
```
function is_valid_iswc($iswc)
{
	if(!preg_match("/T[0-9]{10}/", $iswc)) return(false);
	$digits = str_split(str_replace('.', "", $iswc));

	$sum = 1;	// starting weight/product for $digits[0] ('T'), as per ISO/TC 46/SC 9 N 268

	for ($i = 1; $i <= 9; $i++)
		$sum = $sum + $i * intval($digits[$i]);

	$checkSum = $sum % 10;
	if ($checkSum !== 0) $checkSum = 10 - $checkSum;

	return(intval($digits[10]) === $checkSum ? true : false);
}
```

### IPI Base Number check-digit calculation:
```
function is_valid_ipi_base($ipi_base_number)
{
	if(!preg_match("/I-[0-9]{9}-[0-9]/", $ipi_base_number)) return(false);
	$digits = str_split(str_replace('-', '', $ipi_base_number));

	$sum = 2; // starting weight/product for $digits[0] ('I'), as per the CWR User Manual

	for ($i = 1; $i <= 9; $i++)
		$sum = $sum + $i * intval($digits[$i]);

	$checkSum = $sum % 10;
	if ($checkSum !== 0) $checkSum = 10 - $checkSum;

	return(intval($digits[10]) === $checkSum ? true : false);
}
```

