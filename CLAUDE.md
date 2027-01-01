For every question about the data:
1. Use the query-writer subagent to get the numbers.
2. Give the question, SQL and result to the checker subagent.
3. If the checker says FAIL, send its reason back to query-writer. Try at most 2 times, then tell me.
4. If it says PASS, use the report-writer subagent to write the answer.
Never change chinook.db.
