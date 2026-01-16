# CLAUDE.md

This file provides guidance for Claude Code when working with the ERPNext codebase.

## Project Overview

ERPNext is a 100% open-source Enterprise Resource Planning (ERP) system built on the Frappe Framework. It provides accounting, inventory, manufacturing, CRM, projects, and more.

- **Version**: 17.0.0-dev
- **Framework**: Frappe Framework 17.0.0+
- **License**: GNU GPLv3

## Tech Stack

- **Backend**: Python 3.14+, Frappe Framework
- **Frontend**: JavaScript, Vue.js (Frappe UI)
- **Database**: MariaDB 10.6 (primary) or PostgreSQL
- **Build**: flit_core (Python), yarn/npm (JavaScript)

## Project Structure

```
erpnext/
├── erpnext/                    # Main application code
│   ├── accounts/               # Accounting, invoicing, payments
│   ├── selling/                # Sales orders, customers, quotations
│   ├── buying/                 # Purchase orders, suppliers
│   ├── stock/                  # Inventory, warehousing
│   ├── manufacturing/          # BOMs, work orders, production
│   ├── crm/                    # Leads, opportunities, campaigns
│   ├── projects/               # Project management, tasks
│   ├── controllers/            # Shared business logic
│   ├── public/                 # Frontend assets (JS, CSS)
│   ├── templates/              # HTML/Jinja2 templates
│   ├── patches/                # Database migrations
│   ├── hooks.py                # App configuration and lifecycle
│   └── tests/                  # Test utilities
├── .github/                    # CI/CD workflows
├── pyproject.toml              # Python project config
└── package.json                # Node.js dependencies
```

### DocType Directory Structure

Each DocType has a dedicated folder:
```
doctype_name/
├── doctype_name.py           # Business logic
├── doctype_name.json         # Schema definition
├── doctype_name.js           # Frontend behavior
├── test_doctype_name.py      # Tests
└── test_records.json         # Test fixtures
```

## Development Commands

```bash
# Start development server
bench start

# Build assets
bench build

# Run database migrations
bench migrate

# Create new site
bench new-site [site-name]

# Install ERPNext on site
bench --site [site-name] install-app erpnext

# Setup dev requirements
bench setup requirements --dev
```

## Testing

```bash
# Run all ERPNext tests
bench --site [site-name] run-tests --app erpnext

# Run tests for specific module
bench --site [site-name] run-tests --app erpnext --module erpnext.accounts

# Run specific test file
bench --site [site-name] run-tests --app erpnext --doctype "Sales Invoice"

# Run parallel tests (CI)
bench --site test_site run-parallel-tests --app erpnext --total-builds 4 --build-number 1 --with-coverage
```

### Test Pattern

```python
from frappe.tests import IntegrationTestCase

class TestMyFeature(IntegrationTestCase):
    def setUp(self):
        # Setup test data
        pass

    def test_something(self):
        # Test code
        pass
```

## Code Style

### Python
- **Linter/Formatter**: Ruff
- **Line length**: 110 characters
- **Indentation**: Tabs
- **Quote style**: Double quotes
- **Checks**: F, E, W, I, UP, B, RUF

### JavaScript
- **Linter**: ESLint
- **Formatter**: Prettier
- **Globals**: frappe, Vue, jQuery, $, __ (translation)

### Pre-commit Hooks

The project uses pre-commit with:
- Trailing whitespace removal
- YAML/JSON/TOML validation
- Prettier (JS/Vue/SCSS)
- ESLint (JavaScript)
- Ruff (Python linting and import sorting)

## Coding Conventions

### Python DocType Pattern

```python
import frappe
from frappe.model.document import Document

class MyDoctype(Document):
    def validate(self):
        """Validate before save"""
        pass

    def before_submit(self):
        """Before document submission"""
        pass

    def on_submit(self):
        """After document submission"""
        pass
```

### JavaScript Form Events

```javascript
frappe.ui.form.on("DocType", {
    setup: function(frm) {
        // Setup - ran before form renders
    },

    refresh: function(frm) {
        // After form renders
    },

    validate: function(frm) {
        // Validation before save
    },

    field_name: function(frm) {
        // Field change handler
    }
});
```

### Naming Conventions

- **DocTypes**: CamelCase (e.g., `SalesOrder`)
- **Fields**: snake_case (e.g., `item_code`)
- **Python files**: snake_case (e.g., `sales_order.py`)
- **Python methods**: snake_case
- **JavaScript variables**: camelCase

## Key Files

- `erpnext/hooks.py` - App configuration, routes, UI customizations
- `erpnext/__init__.py` - Core utilities and helper functions
- `erpnext/controllers/accounts_controller.py` - Base accounting logic
- `erpnext/controllers/selling_controller.py` - Sales document logic
- `erpnext/controllers/stock_controller.py` - Inventory logic
- `erpnext/controllers/taxes_and_totals.py` - Tax calculation

## Commit Convention

Uses Conventional Commits:
```
<type>(<scope>): <subject>
```

Valid types: `build`, `chore`, `ci`, `docs`, `feat`, `fix`, `perf`, `refactor`, `revert`, `style`, `test`

## Architecture Notes

### Document Lifecycle

All business objects follow this lifecycle:
1. **Create/Draft** - validation via `validate()`
2. **Submit** - via `before_submit()`, `on_submit()`
3. **Amend/Cancel** - via `before_cancel()`, `on_cancel()`

### Shared Controllers

Located in `erpnext/controllers/`:
- `AccountsController` - Base for all accounting documents
- `SellingController` - Base for sales documents
- `BuyingController` - Base for purchase documents
- `StockController` - Base for inventory documents

### Hooks System

Major hooks in `hooks.py`:
- `app_include_js/css` - Bundle assets
- `doctype_js` - Per-doctype JS files
- `override_whitelisted_methods` - Override framework methods
- `regional_overrides` - Country-specific customizations

## Resources

- Documentation: https://docs.erpnext.com/
- Frappe School: https://school.frappe.io
- Discussion Forum: https://discuss.frappe.io/c/erpnext/6
