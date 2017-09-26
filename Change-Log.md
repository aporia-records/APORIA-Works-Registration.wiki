### 2017-08-28 -- v1.4 (Initial GPL release)

***

### 2017-08-30 -- v1.41 (TIS Rewriting rules based on receiver society)
**BUG FIXES**
- Fixed import of 'REC' record types
- Fixed `sortShares()` so that the Shares array index still starts at 1 rather than 0.

**MINOR CHANGES**
- Work_ID and ISWC now imported into tracks array
- Releases now contain an array to track Track_ID, ISRC, Work_ID, and ISWC for each track in the release
- Optimized functions `addTrack()` and `addRelease()`

**NEW FEATURES**
- TISrewrite: will re-write TIS territories as individual territories to Include for specific societies
   (this is useful if the society in question has trouble evaluating TIS equations)
- Added new functions for use with master-side metadata: `addRightsholder()`, `addContributor()`, `removeWorkDetail()`

***

### 2017-09-15 -- v1.42 changes:
**BUG FIXES**
- `addPerformer():` now returns the correct index of new names
- `'REC'` : fixed a bug that prevented mulitiple ISRCs from generating mulitple records
- group record count is now correct in cases with multiple transaction groups
- Publishers without ownership shares (e.g. administrators) now included in the SPU chain if collection shares are defined

**MINOR CHANGES**
- `'REC'` record output: rewrote encoding loop

**NEW FEATURES**
- `'REC'` record output: added ISRC and EAN/UPC validity checks - now will not include invalid values in `'REC'` record types
- `encode_cwr():` invalid IPI numbers now replaced universally with spaces
- `validateShares():` collection values now checked as part of shares validation - will fail if the collection values in a specified territory sum to zero
- `addPerformer():` artists/performers will now be matched using an IPI value, if one is specified
 
***

### 2017-09-26 -- v1.43 IPI Name Number bug fix/maintenance:
**BUG FIXES**
- `encode_cwr():` leading zeros were removed from IPI Name numbers after the last update -- now fixed
- `writeCWR():` now fails if Submitter Name is missing in the shareholders array

**MINOR CHANGES**
- `validateWork():` now checks the Text Music Relationship for a valid entry, replaces invalid entries with spaces
- `encode_cwr():` error messages now added to the messages array, rather than displayed via `printf()`