# AI Sales Analyst Agents

Ask a question about sales data in plain English, such as *"Did sales drop in 2025, and where?"*, and get a short report.

1. **Query writer** writes the SQL and gets the numbers.
2. **Checker** recalculates them a different way. If they don't match, it sends them back with the reason.
3. **Report writer** turns the checked numbers into a simple report.

In testing, the checker caught a wrong sales total and explained the cause: a table join had counted the same invoices more than once.

**Built with:** Claude Code, SQL and SQLite

## How to run it

You need Claude Code and `sqlite3`.

1. Clone this repo and open the folder in a terminal.
2. Run `claude`.
3. Ask a question about the sales data.

## Files

- `CLAUDE.md`: the order the agents work in
- `.claude/agents/`: the three agents
- `.claude/skills/`: the rules they follow, such as how to calculate revenue
- `chinook.db`: sample data

## Credits

- The structure was inspired by a larger agentic analytics project built with Claude Code.
- Sample data: [Chinook Database](https://github.com/lerocha/chinook-database) by Luis Rocha. See `CHINOOK_LICENSE.md`.
