# spark-arc source dossier

[Source revision](https://github.com/jumpstartscaling/spark-arc/commit/9ffc8d7f1d35e6cb62246ea56ee4efbc32ca66f9) · GitHub ID 1190830756

This dossier describes the pinned source revision. Runtime behavior requires separate verification.

The [coverage ledger](coverage.json) maps 36 tracked paths at the checked commit. It contains 3 manifest or entry-point matches. Inventory groups describe file types. Behavioral review covers only the operations below.

- [Resolve a location from a page slug](https://github.com/jumpstartscaling/spark-arc/blob/9ffc8d7f1d35e6cb62246ea56ee4efbc32ca66f9/src/utils/pseo.ts#L64-L64) — The lookup takes the second path segment as a location slug and returns null when it cannot find a record.

## Review path

Start with the [Harris Matrix](HARRIS.md). Follow the [subsystem traces](SUBSYSTEMS.md) for context and the [Atlas](atlas.json) for structured evidence. Check the pinned source before citing a line. Refresh the ledger and anchors together when updating the revision.

## Source review and commands

The [machine-readable review](atlas.json) records the same links and commands under `source_review`. The links below open the source directories at the reviewed commit.

- [Resolve a location from a page slug](https://github.com/jumpstartscaling/spark-arc/tree/9ffc8d7f1d35e6cb62246ea56ee4efbc32ca66f9/src/utils) · [line 64](https://github.com/jumpstartscaling/spark-arc/blob/9ffc8d7f1d35e6cb62246ea56ee4efbc32ca66f9/src/utils/pseo.ts#L64-L64)

### Verification skills

Repository identification, Git tree reconciliation, Dossier verification, Exact-line source review, Harris evidence tracing. Run the following read-only checks from the repository root with the source revision available. Compare the tree with `5406351e5ef92499083423606e692ff9eac397c1` and the count with 36 tracked entries.

```sh
# Confirm the reviewed tree
git rev-parse 9ffc8d7f1d35e6cb62246ea56ee4efbc32ca66f9^{tree}
# Count tracked entries
git ls-tree -r -z --name-only 9ffc8d7f1d35e6cb62246ea56ee4efbc32ca66f9 | python3 -c "import sys; print(sys.stdin.buffer.read().count(bytes([0])))"
# Read resolve a location from a page slug
git show 9ffc8d7f1d35e6cb62246ea56ee4efbc32ca66f9:src/utils/pseo.ts | nl -ba | sed -n '62,66p'
# Check the dossier JSON
python3 -m json.tool docs/dossier/atlas.json >/dev/null && python3 -m json.tool docs/dossier/coverage.json >/dev/null
```
