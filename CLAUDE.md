# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Factory Inventory Management System Demo with GitHub integration - Full-stack application with Vue 3 frontend, Python FastAPI backend, and in-memory mock data (no database).

## Critical Tool Usage Rules

### Subagents
Use the Task tool with these specialized subagents for appropriate tasks:

- **vue-expert**: Use for Vue 3 frontend features, UI components, styling, and client-side functionality
  - Examples: Creating components, fixing reactivity issues, performance optimization, complex state management
  - **MANDATORY RULE: ANY time you need to create or significantly modify a .vue file, you MUST delegate to vue-expert**
- **code-reviewer**: Use after writing significant code to review quality and best practices
- **Explore**: Use for understanding codebase structure, searching for patterns, or answering questions about how components work
- **general-purpose**: Use for complex multi-step tasks or when other agents don't fit

### Skills
- **backend-api-test** skill: Use when writing or modifying tests in `tests/backend` directory with pytest and FastAPI TestClient

### MCP Tools
- **ALWAYS use GitHub MCP tools** (`mcp__github__*`) for ALL GitHub operations
  - Exception: Local branches only - use `git checkout -b` instead of `mcp__github__create_branch`
- **ALWAYS use Playwright MCP tools** (`mcp__playwright__*`) for browser testing
  - Test against: `http://localhost:3000` (frontend), `http://localhost:8001` (API)

## Stack
- **Frontend**: Vue 3 + Composition API + Vite (port 3000)
- **Backend**: Python FastAPI (port 8001)
- **Data**: JSON files in `server/data/` loaded via `server/mock_data.py`

## Quick Start

```bash
# One command (macOS/Linux)
./scripts/start.sh   # starts both servers
./scripts/stop.sh    # stops both servers

# Manual
cd server && uv run python main.py      # http://localhost:8001
cd client && npm install && npm run dev  # http://localhost:3000
# API docs (Swagger): http://localhost:8001/docs
```

First-time backend setup: `cd server && uv venv && uv sync`

## Running Tests

```bash
# All backend tests
cd tests && uv run pytest -v

# Single file
uv run pytest backend/test_inventory.py -v

# Single test
uv run pytest backend/test_inventory.py::TestInventoryEndpoints::test_get_all_inventory -v

# With coverage
uv run pytest --cov=../server --cov-report=html
```

Test files (51 total): `test_inventory.py` (10), `test_orders.py` (15), `test_dashboard.py` (13), `test_misc_endpoints.py` (13)

## Key Patterns

**Filter System**: 4 filters (Time Period, Warehouse, Category, Order Status) apply to all data via query params. Filter logic checks `!= 'all'` before applying. Categories use lowercase comparison.

**Data Flow**: Vue filters → `useFilters()` composable → `client/src/api.js` → FastAPI (`apply_filters` + Pydantic) → In-memory JSON → computed properties

**Reactivity**: Raw data in refs (`allOrders`, `inventoryItems`), derived state in computed properties. Global filter state is a singleton via `composables/useFilters.js`.

**Date/Quarter Format**: Month as `YYYY-MM`, quarter as `Q1-2025`. Backlog items are enriched with `has_purchase_order` flag at query time.

**i18n**: `composables/useI18n.js` with locale files in `client/src/locales/` (en.js, ja.js).

## API Endpoints

```
GET /api/inventory              # Filters: warehouse, category
GET /api/inventory/{item_id}    # Single item (404 if not found)
GET /api/orders                 # Filters: warehouse, category, status, month (YYYY-MM or Q1-2025)
GET /api/orders/{order_id}      # Single order
GET /api/demand                 # No filters
GET /api/backlog                # No filters (enriches with has_purchase_order)
GET /api/dashboard/summary      # All 4 filters
GET /api/spending/summary       # No filters
GET /api/spending/monthly       # No filters
GET /api/spending/categories    # No filters
GET /api/spending/transactions  # No filters
GET /api/reports/quarterly      # Quarterly performance
GET /api/reports/monthly-trends # Month-over-month trends
```

## Code Style
- Always document non-obvious logic changes with comments

## Common Issues
1. Use unique keys in v-for (not `index`) - use `sku`, `month`, etc.
2. Validate dates before `.getMonth()` calls
3. Update Pydantic models when changing JSON data structure
4. Inventory filters don't support month (no time dimension)
5. Revenue goals: $800K/month single, $9.6M YTD all months
6. Never mutate global mock data arrays — filter on copies

## File Locations
- Views: `client/src/views/*.vue`
- Components: `client/src/components/*.vue`
- Composables: `client/src/composables/` (useFilters.js, useI18n.js, useAuth.js)
- API Client: `client/src/api.js`
- Backend: `server/main.py`, `server/mock_data.py`
- Data: `server/data/*.json`
- Tests: `tests/backend/`
- Styles: `client/src/App.vue`

## Design System
- Colors: Slate/gray (#0f172a, #64748b, #e2e8f0)
- Status: green (delivered) / blue (shipped) / yellow (processing) / red (backordered)
- Charts: Custom SVG (donut charts, progress bars), CSS Grid for layouts
- No emojis in UI
