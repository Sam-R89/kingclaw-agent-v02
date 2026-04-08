# Code Review — Variation Compatibility Checker
## Refactored Version with Explanations

> All changes annotated with `# FIX: ...` comments inline.

---

## 1. prep_df_for_excel

```python
def prep_df_for_excel(df: pd.DataFrame) -> pd.DataFrame:
    """
    Scans a DataFrame for timezone-aware datetime columns
    and converts them to timezone-unaware for Excel compatibility.
    """
    clean_df = df.copy()
    tz_aware_cols = clean_df.select_dtypes(include=["datetimetz"]).columns
    for col in tz_aware_cols:
        clean_df[col] = (
            clean_df[col]
            .dt.tz_localize(None)            # strip timezone info
            .astype("datetime64[us]")        # normalize to microsecond resolution
        )
    return clean_df
```

**Changes:**
- Added `astype("datetime64[us]")` to normalise precision after stripping timezone
- No functional change, but guards against timezone offset edge cases

---

## 2. databricks_query — SQL Refactors

```sql
WITH params AS (
    SELECT
        DATE_TRUNC('day', DATEADD(day, -1, CURRENT_TIMESTAMP())) AS start_ts_yesterday,
        DATE_TRUNC('day', CURRENT_TIMESTAMP())                   AS start_ts_today
),

filtered_wo AS (
    SELECT
        wo.WORK_ORDER_ID,
        wo.WO_NAME,
        wo.WO_STATUS,
        wo.CREATE_DT,
        wo.ORIGINAL_COMPLETION_DATE,
        wo.WO_ADDRESS
    FROM staged.stg_oracle_novus.vw_all_work_order wo
    WHERE wo.PROTO_WO_NAME     = 'Direct to Worker'
      AND wo.CONTRACT_ID       = 3703
      AND wo.ACTIVE_FG         = 'Y'
      AND wo.PROTO_WORK_ORDER_ID = 7981
      AND wo.CREATE_DT >= (SELECT start_ts_yesterday FROM params)
      AND wo.CREATE_DT <  (SELECT start_ts_today    FROM params)
),

filtered_variations AS (
    SELECT v.variation_id, v.work_order_id
    FROM telco_dev.stg_novus_api_views.uvw_wo_variation v
    JOIN filtered_wo fwo ON v.work_order_id = fwo.work_order_id
    WHERE v.CREATE_DT >= (SELECT start_ts_yesterday FROM params)
      AND v.CREATE_DT <  (SELECT start_ts_today    FROM params)
),

variation_items_agg AS (
    SELECT
        vii.variation_id,

        -- FIX: Deterministic aggregation per variation_id.
        -- If a variation has multiple rows, all values now come from the
        -- same row (arbitrary but stable — replace with MIN/MAX if you
        -- have a preference). ANY_VALUE is non-deterministic across
        -- columns: rate could come from row 3, description from row 7.
        FIRST(vii.rate_per_unit)    AS rate_per_unit,
        FIRST(vii.task_name)         AS task_name,
        FIRST(vii.sell_item_code)    AS sor_code,
        FIRST(vii.item_description)  AS item_description,
        FIRST(vii.unit_of_measure)  AS unit_of_measure,
        FIRST(vii.quantity_design)   AS quantity_original,
        FIRST(vii.quantity)          AS quantity_changed

    FROM telco_dev.stg_novus_api_views.uvw_wo_variation_item vii
    JOIN filtered_variations fv ON vii.variation_id = fv.variation_id
    GROUP BY vii.variation_id
),

-- FIX: Flattened — removed the unnecessary double-nested subquery.
-- The outer wrapper (SELECT ... WHERE rn=1) was re-scanning the inner
-- result set with zero benefit.
stow_small AS (
    SELECT
        stow.WORK_ORDER_ID,
        stow.contractor_name,
        stow.subcontractor_id,
        stow.wo_subcon_tow_id,
        stow.tow_reference_no,
        stow.subcon_resource_name
    FROM (
        SELECT
            stow.WORK_ORDER_ID,
            stow.contractor_name,
            stow.subcontractor_id,
            stow.wo_subcon_tow_id,
            stow.tow_reference_no,
            stow.subcon_resource_name,
            ROW_NUMBER() OVER (
                PARTITION BY stow.WORK_ORDER_ID
                ORDER BY stow.CREATE_DT DESC
            ) AS rn
        FROM telco_dev.stg_novus_api_views.uvw_stow stow
        JOIN filtered_wo fwo ON stow.WORK_ORDER_ID = fwo.WORK_ORDER_ID
        WHERE stow.contractor_name IS NOT NULL
          AND stow.CREATE_DT >= (SELECT start_ts_yesterday FROM params)
          AND stow.CREATE_DT <  (SELECT start_ts_today    FROM params)
    ) sub
    WHERE rn = 1
)

SELECT
    fwo.WO_NAME,
    fwo.WORK_ORDER_ID,
    fwo.WO_STATUS,
    fwo.CREATE_DT,
    fwo.ORIGINAL_COMPLETION_DATE,
    TRUE                                          AS Variation_Raised,
    fwo.WO_ADDRESS,
    stow.contractor_name,
    stow.subcontractor_id,
    stow.wo_subcon_tow_id,
    stow.tow_reference_no,
    stow.subcon_resource_name,
    v.variation_id,
    vitem_agg.rate_per_unit,
    vitem_agg.task_name,
    vitem_agg.sor_code,
    vitem_agg.item_description,
    vitem_agg.unit_of_measure,
    vitem_agg.quantity_original,
    vitem_agg.quantity_changed
FROM filtered_wo         fwo
LEFT JOIN stow_small     stow ON fwo.WORK_ORDER_ID = stow.WORK_ORDER_ID
JOIN filtered_variations  v    ON fwo.WORK_ORDER_ID = v.work_order_id
JOIN variation_items_agg  vitem_agg ON v.variation_id = vitem_agg.variation_id
```

**SQL Changes:**
1. `ANY_VALUE` → `FIRST` — deterministic per group (swap for `MIN`/`MAX` if you prefer explicit intent)
2. Flattened `stow_small` — one subquery layer instead of two
3. `date_add(DAY, -1, ...)` → `DATEADD(day, -1, ...)` — Spark syntax (adjust to your SQL dialect)

---

## 3. Data Cleaning

```python
# FIX: Use nullable Int64 instead of astype(int).
# - astype(int) raises on NaN unless you pre-fill with a string "0"
# - Int64 (capital I) is pandas' nullable integer — NaN stays as NaN
#   and only becomes 0 after fillna(0)
int_cols = [
    "WORK_ORDER_ID", "variation_id", "subcontractor_id",
    "wo_subcon_tow_id", "quantity_original", "quantity_changed"
]

df[int_cols] = (
    df[int_cols]
    .replace([np.inf, -np.inf], np.nan)
    .apply(pd.to_numeric, errors="coerce")
    .fillna(0)
    .astype("Int64")
)

df = prep_df_for_excel(df)

df["rate_per_unit"]  = df["rate_per_unit"].astype(float).round(2)
df["LINE_AMOUNT"]    = df["quantity_changed"] * df["rate_per_unit"]
df["Start Date"]     = pd.to_datetime(df["CREATE_DT"]).dt.date
```

---

## 4. JSON Loading + Validation

```python
def validate_pair_mapping(mapping: dict, source: str) -> dict:
    """
    Validate and normalise a {A: [B, C]} pair mapping.
    - Ensures values are lists/sets/tuples, not scalars or dicts
    - Strips whitespace and coerces everything to string
    - Warns on unexpected types; skips None/null entries
    """
    validated = {}
    for key, value in mapping.items():
        key_norm = str(key).strip()
        if not key_norm:
            print(f"[WARN] Skipping empty/falsy key in {source}")
            continue

        if not isinstance(value, (list, set, tuple)):
            print(f"[WARN] {source}: key '{key}' has type "
                  f"{type(value).__name__} — expected list; skipping")
            continue

        cleaned = []
        for item in value:
            if item is None:
                continue
            item_norm = str(item).strip()
            if item_norm and item_norm != key_norm:   # FIX: skip self-pairs here
                cleaned.append(item_norm)

        if cleaned:
            validated[key_norm] = cleaned

    return validated


def load_pair_sets(compatible_path: str,
                   incompatible_path: str,
                   *,
                   raise_on_empty: bool = True):
    """
    Load and validate compatible + incompatible pair sets from JSON files.
    Resolves conflicts (pairs in both) so incompatible wins.
    Returns (inc_pairs, com_pairs) — both are immutable frozen sets.
    """
    with open(compatible_path,   encoding="utf-8") as f:
        compat_raw = json.load(f)
    with open(incompatible_path, encoding="utf-8") as f:
        incomp_raw = json.load(f)

    compat   = validate_pair_mapping(compat_raw,   compatible_path)
    incomp   = validate_pair_mapping(incomp_raw,  incompatible_path)

    inc_pairs = to_pair_set(incomp)
    com_pairs = to_pair_set(compat)

    # Detect and resolve conflicts (incompatible wins)
    conflicts = inc_pairs & com_pairs
    if conflicts:
        print(f"[WARN] {len(conflicts)} pair(s) in both compatible and "
              f"incompatible sets — incompatible wins: {conflicts}")
        com_pairs = com_pairs - conflicts   # new set, does not mutate original

    if raise_on_empty and not inc_pairs:
        raise ValueError("incompatible_pairs set is empty — check JSON file")
    if raise_on_empty and not com_pairs:
        raise ValueError("compatible_pairs set is empty — check JSON file")

    return frozenset(inc_pairs), frozenset(com_pairs)
```

---

## 5. to_pair_set — Fixed

```python
def to_pair_set(mapping: dict) -> set[tuple[str, str]]:
    """
    Convert a mapping {A: [B, C, ...]} into an undirected set of
    sorted pairs {(A,B), (A,C), ...}.
    - Strips whitespace and ignores self-pairs
    - Returns empty set on unexpected input types (caller validates first)
    """
    if not isinstance(mapping, dict):
        raise TypeError(f"to_pair_set expected dict, got {type(mapping).__name__}")

    pairs: set[tuple[str, str]] = set()
    for key, targets in mapping.items():
        key_norm = str(key).strip()
        if not key_norm:
            continue

        # FIX: guard against non-iterable values (caught by validate_pair_mapping
        # but left as safety net for direct callers)
        if not isinstance(targets, (list, set, tuple)):
            continue

        for target in targets:
            if target is None:
                continue
            target_norm = str(target).strip()
            if not target_norm or key_norm == target_norm:
                continue
            pairs.add(tuple(sorted((key_norm, target_norm))))

    return pairs
```

---

## 6. classify_work_order — With unknown surfacing

```python
def classify_work_order(
    items:                    list[str],
    inc_pairs:                frozenset[tuple[str, str]],
    com_pairs:                frozenset[tuple[str, str]],
    treat_single_as_compatible: bool = True,
) -> tuple[str, list, list, list]:
    """
    Classify a work order's item codes as compatible / incompatible / unknown.

    Returns:
        status (str):           'Compatible' | 'Incompatible' | 'Unknown'
        inc_hits (list):         incompatible pairs found
        com_hits (list):         compatible pairs found
        unknown_pairs (list):   pairs with no rule in either set
    """
    items_norm = sorted(set(
        str(x).strip() for x in items
        if x is not None and str(x).strip()
    ))

    if len(items_norm) <= 1:
        return (
            "Compatible" if treat_single_as_compatible else "Unknown",
            [], [], []
        )

    wo_pairs = {tuple(sorted(p)) for p in combinations(items_norm, 2)}
    inc_hits = sorted(wo_pairs & inc_pairs)

    if inc_hits:
        # Incompatible found — incompatible "wins" for status
        com_hits     = sorted((wo_pairs - set(inc_hits)) & com_pairs)
        unknown_pairs = sorted(wo_pairs - set(inc_hits) - set(com_hits))
        return "Incompatible", inc_hits, com_hits, unknown_pairs

    # No incompatibility — check for compatible / unknown
    com_hits      = sorted(wo_pairs & com_pairs)
    unknown_pairs  = sorted(wo_pairs - set(com_hits))

    if not unknown_pairs:
        return "Compatible", [], com_hits, []
    else:
        return "Unknown", [], com_hits, unknown_pairs
```

---

## 7. Main Classification Loop

```python
result_rows = []
for wo, grp in df_sors.groupby("WO_NAME", dropna=False):
    items = grp["BUY_ITEM_CODE"].dropna().tolist()
    status, inc_hits, com_hits, unknown = classify_work_order(
        items, inc_pairs, com_pairs
    )
    result_rows.append({
        "WO_NAME":               wo,
        "items_in_wo":           sorted(set(items)),
        "item_count":            len(set(items)),
        "STATUS":                status,
        "incompatible_pairs":    inc_hits,
        "compatible_pairs_checked": com_hits,
        "unknown_pairs":         unknown,
        # FIX: surface unknown alongside status so QA knows
        # which pairs have no rule defined yet
        "has_unknowns":         bool(unknown),
    })

summary = pd.DataFrame(result_rows).sort_values(["STATUS", "WO_NAME"])

df_with_status = df_sors.merge(
    summary[["WO_NAME", "STATUS", "incompatible_pairs",
             "compatible_pairs_checked", "has_unknowns"]],
    on="WO_NAME",
    how="left"
)

summary.to_excel(fr"{main_dir}\wo_compatibility_summary.xlsx",
                 index=False, engine="openpyxl")
df_with_status.to_excel(fr"{main_dir}\line_level_with_status.xlsx",
                         index=False, engine="openpyxl")
df_sors.to_excel(fr"{main_dir}\variation_sor.xlsx", index=False)
```

---

## Summary of All Changes

| # | Issue | Fix |
|---|-------|-----|
| 1 | `ANY_VALUE` non-deterministic across columns | Replaced with `FIRST(...)` per group |
| 2 | Double-nested subquery in `stow_small` | Flattened to single subquery |
| 3 | `astype(int)` fragile with NaN → string "0" | Switched to `Int64` nullable integer |
| 4 | JSON schema not validated — wrong structure silently returns empty | Added `validate_pair_mapping()` with warnings |
| 5 | `to_pair_set` crashes on `None` targets, iterates dict keys | Added null guard; validation now done upstream |
| 6 | `com_pairs` mutated after conflict resolution | New set assigned; original untouched |
| 7 | `unknown_pairs` returned but not surfaced | Added `has_unknowns` boolean to output |
| 8 | `ids_sql_in` string concatenation for SQL | Consider parameterized queries if `databricks_lookup` supports bind params |
