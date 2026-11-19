# FAQ

**Why does this repo look synthetic?**
It is. It was seeded to give the GitHub connector deterministic data to read: every issue, PR and wiki page here exists for an indexing test run.

**Why duplicate `add` and `greet` in two languages?**
To test that the connector distinguishes files by extension and does not deduplicate similarly-named symbols across files.

**Who owns this repo?**
@Binviya. It is private.

**Can I break it?**
Yes, freely — it exists to be changed. Any connector test can be re-run after edits.
