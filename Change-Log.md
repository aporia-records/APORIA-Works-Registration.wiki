### 2017-08-28 -- v1.4 (Initial GPL release)

### 2017-08-30 -- v1.41 (TIS Rewriting rules based on receiver society)
**BUG FIXES**
- Fixed import of 'REC' record types
- Fixed sortShares() so that the Shares array index still starts at 1 rather than 0.

**MINOR CHANGES**
- Work_ID and ISWC now imported into tracks array
- Releases now contain an array to track Track_ID, ISRC, Work_ID, and ISWC for each track in the release
- Optimized functions addTrack() and addRelease()

**NEW FEATURES**
- TISrewrite: will re-write TIS territories as individual territories to Include for specific societies
   (this is useful if the society in question has trouble evaluating TIS equations)
- Added new functions for use with master-side metadata: addRightsholder(), addContributor(), removeWorkDetail()

