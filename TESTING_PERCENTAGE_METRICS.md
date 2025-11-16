# Manual Testing Guide: Configurable Percentage Metric Calculation

This guide will help you test the new "Percentage metric calculation" feature in Table charts.

## Prerequisites

1. Rebuild the frontend:
   ```bash
   cd superset-frontend
   npm run build-dev
   # or start dev server
   npm start
   ```

2. Ensure you have a dataset with multiple records and numeric metrics

## Test Scenarios

### Scenario 1: Basic "Row Limit" Mode (Default Behavior)

**Setup:**
1. Create a new Table chart
2. Set Query Mode to "Aggregate"
3. Add a groupby column (e.g., "country", "product_name")
4. Add a metric (e.g., SUM(sales))
5. Add the same metric to "Percentage metrics"
6. Set Row limit to 10
7. Leave "Percentage metric calculation" as "Row limit" (or don't set it)

**Expected Result:**
- Table shows top 10 rows
- Percentage column shows percentages that sum to ~100%
- Example: If top 10 products have sales of $100, $90, $80, ..., percentages will be 16.7%, 15%, 13.3%, etc.

---

### Scenario 2: "All Records" Mode

**Setup:**
1. Use the same chart from Scenario 1
2. Change "Percentage metric calculation" to "All records"

**Expected Result:**
- Table still shows top 10 rows
- Percentage column shows contribution to TOTAL dataset
- Example: If top 10 products have sales totaling $1000, but ALL products total $5000, the percentages will be lower (20% total across top 10)
- The percentages in the visible rows will sum to LESS than 100%

**Verification:**
- Switch back to "Row limit" - percentages should increase
- Switch to "All records" - percentages should decrease
- The actual sales values should remain the same in both modes

---

### Scenario 3: Combination with "Show Totals"

**Setup:**
1. Use the chart from Scenario 2 (All records mode)
2. Enable "Show summary" checkbox

**Expected Result:**
- Table shows top 10 rows plus a totals row at the bottom
- In the totals row:
  - Regular metrics show the sum of ALL records (not just visible 10)
  - Percentage metrics show 100% (since totals represent the full dataset)

**Verification:**
- The sum shown in totals row should be larger than the sum of visible rows
- Percentage column in totals row should show 100% (or 1.0 if not formatted)

---

### Scenario 4: Server Pagination with "All Records"

**Setup:**
1. Create a new Table chart
2. Enable "Server pagination"
3. Set Server Page Length to 10
4. Add groupby, metrics, and percentage metrics
5. Set "Percentage metric calculation" to "All records"

**Expected Result:**
- Table shows 10 rows per page
- Pagination controls appear at bottom
- Percentages are calculated based on full dataset (all pages)
- When navigating between pages, percentages remain consistent

**Verification:**
- Navigate to page 2, 3, etc.
- Percentages should be based on full dataset, not just the current page
- Switch to "Row limit" mode - percentages should change to be relative to current page

---

### Scenario 5: Multiple Percentage Metrics

**Setup:**
1. Create a new Table chart
2. Add groupby (e.g., "region")
3. Add multiple metrics (e.g., SUM(sales), SUM(profit), COUNT(*))
4. Add ALL metrics to "Percentage metrics"
5. Set Row limit to 5
6. Set "Percentage metric calculation" to "All records"

**Expected Result:**
- Table shows original columns: region, SUM(sales), SUM(profit), COUNT(*)
- Table also shows percentage columns: %SUM(sales), %SUM(profit), %COUNT(*)
- Each percentage column is calculated independently based on full dataset totals

---

### Scenario 6: Time Comparison with "All Records"

**Setup:**
1. Create a new Table chart with a temporal column
2. Enable "Time Comparison" (e.g., "1 year ago")
3. Add metrics and percentage metrics
4. Set "Percentage metric calculation" to "All records"

**Expected Result:**
- Table shows comparison columns (Main, #, △, %)
- Percentage metrics are calculated for both current period and comparison period
- Each period's percentages are based on their respective full dataset totals

---

### Scenario 7: No Percentage Metrics

**Setup:**
1. Create a Table chart
2. Add groupby and regular metrics
3. Do NOT add any percentage metrics

**Expected Result:**
- "Percentage metric calculation" control should NOT be visible
- Chart works normally without percentage calculations

---

### Scenario 8: Row Limit vs All Records - Side by Side Comparison

**Setup:**
1. Create two identical Table charts
2. Both with Row limit = 10, same metrics and percentage metrics
3. Chart A: "Percentage metric calculation" = "Row limit"
4. Chart B: "Percentage metric calculation" = "All records"

**Expected Result:**

| Chart A (Row Limit) | Chart B (All Records) |
|---------------------|------------------------|
| Percentages sum to ~100% | Percentages sum to <100% |
| Shows contribution within visible rows | Shows true contribution to total |
| Useful for relative comparison | Useful for understanding overall impact |

---

## Edge Cases to Test

### Edge Case 1: No Row Limit
- Set Row limit to 0 (no limit)
- Both modes should produce identical results (since all records are shown)

### Edge Case 2: Dataset Smaller Than Row Limit
- Set Row limit to 1000 on a dataset with only 50 records
- Both modes should produce identical results

### Edge Case 3: Null Values
- Ensure percentage calculation handles null/zero values gracefully
- Percentages should be null or 0 where appropriate

### Edge Case 4: Single Record
- Dataset with only 1 record
- Percentage should be 100% in both modes

---

## Performance Testing

1. **Large Dataset Test:**
   - Use dataset with 1M+ records
   - Set Row limit to 100
   - Enable "All records" mode
   - Verify query completes in reasonable time (additional query overhead)

2. **Query Count Verification:**
   - Open browser DevTools Network tab
   - Filter for API calls
   - "Row limit" mode: Should see 1 query (or 2 with show_totals)
   - "All records" mode: Should see 2 queries (or still 2 if show_totals already enabled)

---

## Validation Checklist

- [ ] "Percentage metric calculation" control appears only when percentage metrics are configured
- [ ] Default behavior (Row limit) works correctly
- [ ] All records mode shows correct percentages based on full dataset
- [ ] Show totals displays 100% in totals row when using all records mode
- [ ] Server pagination works with both modes
- [ ] Time comparison works with all records mode
- [ ] Switching between modes updates the chart correctly
- [ ] No JavaScript errors in browser console
- [ ] Percentages are formatted correctly (e.g., 0.234 shows as 23.4%)
- [ ] Both modes work with time comparison enabled
- [ ] Multiple percentage metrics all calculate correctly

---

## Debugging Tips

If percentages don't appear:
1. Check browser console for JavaScript errors
2. Verify the frontend was rebuilt after code changes
3. Check Network tab to see if auxiliary query is being sent (for all_records mode)
4. Ensure percentage metrics are actually configured in the chart

If percentages are incorrect:
1. Verify the calculation mode setting
2. Check if row limit is affecting the expected behavior
3. Look at the raw data returned by the query
4. Verify totals are being fetched correctly in all_records mode

---

## Success Criteria

✅ Users can choose between "Row limit" and "All records" calculation modes
✅ "Row limit" mode maintains backward compatibility (default behavior)
✅ "All records" mode correctly calculates percentages using full dataset totals
✅ Show totals feature works correctly with both modes
✅ Switching modes updates the chart without errors
✅ UI is intuitive and controls appear/hide appropriately
