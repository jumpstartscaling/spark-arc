# spark-arc source dossier

[Source revision](https://github.com/jumpstartscaling/spark-arc/commit/9ffc8d7f1d35e6cb62246ea56ee4efbc32ca66f9) · GitHub ID 1190830756

This dossier describes the pinned source revision. Runtime behavior requires separate verification.

The [coverage ledger](coverage.json) maps 36 tracked paths at the checked commit. It contains 3 manifest or entry-point matches. Inventory groups describe file types. Behavioral review covers only the operations below.

- [Resolve a location from a page slug](https://github.com/jumpstartscaling/spark-arc/blob/9ffc8d7f1d35e6cb62246ea56ee4efbc32ca66f9/src/utils/pseo.ts#L64-L64) — The lookup takes the second path segment as a location slug and returns null when it cannot find a record.

## Review path

Start with the [Harris Matrix](HARRIS.md). Follow the [subsystem traces](SUBSYSTEMS.md) for context and the [Atlas](atlas.json) for structured evidence. Check the pinned source before citing a line. Refresh the ledger and anchors together when updating the revision.
