# Contract: Event schema

This is the **shared data contract** between parsing (Gaurav), the database (Marcelo) and the agents (Hari). Every part of IncidentRoom reads events in this shape. Changing it requires a PR that all three members approve.

## Source format (HDFS_v1)

A raw HDFS_v1 line looks like this:

```
081109 203615 148 INFO dfs.DataNode$PacketResponder: PacketResponder 1 for block blk_38865049064139660 terminating
```

| Part | Example | Meaning |
|---|---|---|
| date | `081109` | yyMMdd (2008-11-09) |
| time | `203615` | HHmmss |
| pid | `148` | process/thread id |
| level | `INFO` | log level |
| component | `dfs.DataNode$PacketResponder` | emitting component |
| content | `PacketResponder 1 for block blk_... terminating` | free text, may mention one or more block IDs |

HDFS_v1 has **no time zone** in its lines. We keep the original string and store a normalised timestamp **assumed UTC**, with a flag that records that assumption.

## Event record

| Field | Type | Required | Notes |
|---|---|---|---|
| `line_id` | int | yes | 1-based position in the original file. **Stable and never reused.** This is what every citation points to. |
| `source_file` | str | yes | File name + SHA-256 of the raw file it came from |
| `raw` | str | yes | The original line, byte-for-byte (minus the trailing newline). Never modified. |
| `timestamp_raw` | str \| null | yes | e.g. `"081109 203615"`; `null` if missing |
| `timestamp_utc` | ISO-8601 str \| null | yes | e.g. `"2008-11-09T20:36:15Z"`; `null` if missing or unparseable |
| `tz_assumed` | bool | yes | `true` when the source had no time zone (always true for HDFS_v1) |
| `pid` | int \| null | yes | |
| `level` | str \| null | yes | `INFO`, `WARN`, `ERROR`, ... |
| `component` | str \| null | yes | |
| `content` | str | yes | Message part only |
| `block_ids` | list[str] | yes | All `blk_-?\d+` matches in `content`; may be empty |
| `template_id` | int | yes | Drain3 cluster id |
| `template` | str | yes | Drain3 template, e.g. `PacketResponder <*> for block <*> terminating` |
| `parse_status` | `"ok"` \| `"partial"` \| `"failed"` | yes | `failed` lines are **kept**, never dropped |
| `is_duplicate_of` | int \| null | yes | `line_id` of an earlier identical line, if any (duplicates are flagged, not removed) |

## Block label record (from `anomaly_label.csv`)

| Field | Type | Notes |
|---|---|---|
| `block_id` | str | e.g. `blk_-1608999687919862906` |
| `label` | `"Normal"` \| `"Anomaly"` | Benchmark label. **Anomaly ≠ root cause.** |
| `split` | `"dev"` \| `"heldout"` | Held-out blocks are never used for training or tuning |

## Invariants (tested)

1. Line count of the raw file == number of event records.
2. `raw` of every event equals the corresponding line of the raw file.
3. `line_id`s are unique and contiguous from 1.
4. A block appears in exactly one split.
