# Subsystem traces  /  spark-arc

## Resolve a location from a page slug

The lookup takes the second path segment as a location slug and returns null when it cannot find a record.

[Source at line 64](https://github.com/jumpstartscaling/spark-arc/blob/9ffc8d7f1d35e6cb62246ea56ee4efbc32ca66f9/src/utils/pseo.ts#L64-L64) · [Machine evidence](https://github.com/jumpstartscaling/spark-arc/blob/9ffc8d7f1d35e6cb62246ea56ee4efbc32ca66f9/src/utils/pseo.ts#L61) · [Explanation basis](https://github.com/jumpstartscaling/spark-arc/blob/9ffc8d7f1d35e6cb62246ea56ee4efbc32ca66f9/src/utils/pseo.ts#L62)

The slug is split on slashes and parts[1] is compared with the location records.

The source establishes a candidate operation. Its running consumer and revision have not been verified.

