# Hand-off: Chunk Merging in MultiQC (Porechop Only)

## 1\. Background & Goal

We need to implement **chunk merging** for MultiQC to handle samples split into chunks (e.g., `SAMPLE_div001`, `SAMPLE_div002`).

**Current Behavior:** MultiQC reports these as separate samples or overwrites the entry if sample name cleaning removes the suffix.
**Desired Behavior:**

1.  **Identify** chunks as the same sample (via filename cleaning config).
2.  **Merge** their statistics (sum counts) into a single row.
3.  **Safety:** Warn if metadata/non-numeric fields conflict between chunks.
4.  **Opt-in:** This behavior is configurable via a feature flag.

**Scope:**

  * **Module Implementation:** Implement merging logic entirely within the **Porechop** module.
  * **No Shared Code:** We are strictly avoiding shared utilities for now. Logic will be local to the module to ensure flexibility.

## 2\. Design Decisions

### A. Identification (Config-driven)

Use `extra_fn_clean_exts` with **module scope**.

  * **Porechop:** We configure a regex to strip `_div\d+$` for `porechop` only. This creates a name collision (`SAMPLE`), acting as the signal to merge.
  * **Other Modules:** Do *not* apply this regex. They see unique names, no collision occurs, and they report separate rows.

### B. Aggregation (Local Logic)

Use a feature flag: `sample_merge: { porechop: true }`.

  * **Logic:** The Porechop module iterates through files. If it finds an existing entry for a sample name *and* the flag is true, it performs a merge (sums integers/floats, checks string conflicts).

## 3\. Implementation Plan

### Step 1: Core Configuration

**File:** `multiqc/config.py`
Register the new configuration dictionary.

```python
# [ADD] Feature flag for merging per module
sample_merge: Dict[str, bool] = {}
```

### Step 2: Porechop Implementation

**File:** `multiqc/modules/porechop/porechop.py`

**Refactor Logic:**

1.  **`parse_logs`**: Update to return a dict of **raw counts only** (remove all percentage calculations).
2.  **`__init__`**:
      * Read `config.sample_merge.get('porechop')`.
      * Loop through files.
      * Clean sample names.
      * **Collision Handling:**
          * If `sample_merge=True` and sample exists: **Merge**.
              * Iterate keys in new data.
              * If numeric: `existing[k] += new[k]`
              * If text mismatch: Log warning, keep existing.
          * Else: **Overwrite/Set**.
      * **Post-processing:** Calculate percentages (Start Trimmed %, etc.) *after* the file loop.

**Code Skeleton:**

```python
class MultiqcModule(BaseMultiqcModule):
    def __init__(self):
        # ... setup ...
        self.should_merge = config.sample_merge.get("porechop", False)
        self.porechop_data = dict()

        for f in self.find_log_files("porechop", filehandles=True):
            parsed_data = self.parse_logs(f) # Returns RAW counts
            s_name = self.clean_s_name(f["s_name"], f)

            if self.should_merge and s_name in self.porechop_data:
                # Local Merge Logic
                for k, v in parsed_data.items():
                    if k in self.porechop_data[s_name]:
                        # Sum numbers
                        if isinstance(v, (int, float)) and not isinstance(v, bool):
                             self.porechop_data[s_name][k] += v
                        # Check text conflicts
                        elif self.porechop_data[s_name][k] != v:
                             log.warning(f"Conflicting values for {k} in {s_name}: keeping original.")
                    else:
                        self.porechop_data[s_name][k] = v
            else:
                self.porechop_data[s_name] = parsed_data

            self.add_data_source(f, s_name=s_name)

        # ... Post-process percentages here ...
```

## 4\. Verification

Create `multiqc_config.yaml`:

```yaml
extra_fn_clean_exts:
  - type: regex
    pattern: '_div\d+$'
    module: [porechop]

sample_merge:
  porechop: true
```

Run with test logs containing `_div001`/`_div002`. Verify Porechop rows are merged and summed.
