# AUTOQMS – Quality Management System

## 1. Project Overview

AUTOQMS is a standalone Quality Management System (QMS) application developed using the Frappe Framework v16.

The application provides a quality-control dashboard and foundational quality-management records.

### Implemented Features

- **Executive Dashboard:** Displays quality-control KPIs, inspection status, non-conformance severity, open NCR/CAPA examples, and recent inspection examples.
- **Quality Inspection:** Records inspection date, inspection type, inspection result, inspector, and remarks.
- **Supplier Management:** Stores supplier details, contact information, supplier code, and supplier status.

**Important:** The dashboard currently uses demonstration data. It is not connected to live data from the AUTOQMS Node.js/Express application.

## 2. Technology Stack and Verified Versions

| Component | Verified Version |
|---|---|
| Frappe Framework | 16.65.0 |
| Frappe branch | version-16 |
| Frappe Git commit | `314dec450f578db4f4cd1987b152563648b32010` |
| Python | 3.14.4 |
| Node.js | 24.24.0 |
| MariaDB | 11.8.6 |
| Redis | 8.0.5 |
| Frappe Bench CLI | 5.31.1 |
| Yarn | 1.22.22 |

The versions above are those verified in the development environment.

## 3. Development Environment

The application was developed and tested locally using:

- Windows 11
- WSL2
- Ubuntu 24.04 LTS

The project was not developed or tested on macOS.

## 4. Prerequisites

Install and configure the following before setting up the application:

- Python 3.14
- Node.js 24
- MariaDB 11.8
- Redis or Valkey 6 or newer
- Yarn
- Frappe Bench CLI
- Git
- Required system build dependencies

MariaDB and Redis/Valkey services must be available before creating a Frappe site.

## 5. Frappe Version Pinning

This project was developed against the following exact Frappe source revision:

- Branch: `version-16`
- Version: `16.65.0`
- Commit: `314dec450f578db4f4cd1987b152563648b32010`

After initializing a Bench with the version-16 branch, check out the exact tested revision:

```bash
cd apps/frappe
git checkout 314dec450f578db4f4cd1987b152563648b32010
```

Verify the revision:

```bash
git rev-parse HEAD
```

The output should match the commit listed above.

## 6. Installation and Setup

The following instructions describe a local development setup.

### Step 1: Create a Bench directory

```bash
bench init autoqms-bench --frappe-branch version-16
```

### Step 2: Enter the Bench directory

```bash
cd autoqms-bench
```

### Step 3: Pin the Frappe revision

```bash
cd apps/frappe
git checkout 314dec450f578db4f4cd1987b152563648b32010
cd ../..
```

### Step 4: Obtain the AUTOQMS source

Place the delivered AUTOQMS application source folder inside the Bench `apps` directory.

The resulting path should be:

```text
autoqms-bench/apps/autoqms
```

The application folder must contain its `pyproject.toml`, `README.md`, and `autoqms` Python package.

### Step 5: Set up application requirements

From the Bench directory, run:

```bash
bench setup requirements
```

### Step 6: Create a local site

```bash
bench new-site autoqms.localhost
```

Follow the prompts to configure the MariaDB root password and the new site's Administrator password.

### Step 7: Install AUTOQMS

```bash
bench --site autoqms.localhost install-app autoqms
```

### Step 8: Build application assets

```bash
bench build --app autoqms
```

### Step 9: Run database migrations

```bash
bench --site autoqms.localhost migrate
```

### Step 10: Start the development server

```bash
bench start
```

Open the local site:

```text
http://autoqms.localhost:8000
```

Log in using the Administrator credentials created during site setup.

## 7. Application Structure

The main application source structure is:

```text
autoqms/
├── README.md
├── pyproject.toml
├── license.txt
└── autoqms/
    ├── hooks.py
    ├── modules.txt
    └── autoqms/
        ├── doctype/
        │   ├── supplier/
        │   │   ├── __init__.py
        │   │   ├── supplier.json
        │   │   └── supplier.py
        │   └── quality_inspection/
        │       ├── __init__.py
        │       ├── quality_inspection.json
        │       └── quality_inspection.py
        └── page/
            └── autoqms_executive_da/
                ├── __init__.py
                ├── autoqms_executive_da.json
                ├── autoqms_executive_da.vue
                └── autoqms_executive_da.island.js
```

### Main Application Components

- `supplier.json`: Supplier DocType definition.
- `supplier.py`: Supplier controller.
- `quality_inspection.json`: Quality Inspection DocType definition.
- `quality_inspection.py`: Quality Inspection controller.
- `autoqms_executive_da.vue`: Executive Dashboard user interface.
- `autoqms_executive_da.json`: Dashboard Page configuration.
- `autoqms_executive_da.island.js`: Frappe UI island entry point.

## 8. Installation Verification

A fresh local test site named `autoqms-test.localhost` was created to verify application installation.

The following checks were completed successfully:

- AUTOQMS installed on the fresh test site.
- Frappe version 16.65.0 and AUTOQMS version 0.0.1 appeared in the installed-app list.
- Supplier DocType was present.
- Quality Inspection DocType was present.
- AUTOQMS Executive Dashboard Page was present.

This verifies that the application and its principal DocType and Page definitions can be installed on a fresh Frappe site.

## 9. Integration Scope and Current Limitations

AUTOQMS Express is a separate application built using Node.js 24 and Express.

The Frappe application runs independently. Integration between the two applications is outside the scope of this development task and will be handled separately.

Current limitations:

- Dashboard KPI values and chart data are demonstration data.
- Dashboard navigation items are visual placeholders.
- Live dashboard calculations and reporting are not yet implemented.
- Integration with AUTOQMS Express is not included.
- Production deployment is not included.
- Development and testing were performed on Windows 11 with WSL2 and Ubuntu 24.04 LTS, not macOS.

## 10. License

MIT License.

Refer to the included `license.txt` file for license information.
