# SQL Manual Testing Practice — DVD Rental System

## Project Overview
This repository is a **portfolio project** demonstrating foundational **SQL testing skills** for a QA role. The project focuses on **database-level validation** using a PostgreSQL sample database (dvdrental/pagila schema). There is no UI or backend application—testing is performed entirely through **SQL queries** to verify business rules, data integrity, and referential constraints.

---

## Dataset & Domain Summary
The database represents a **DVD rental business** with the following key entities:
- **Films** (catalog, categories, actors)
- **Inventory** (physical copies per store)
- **Customers** (addresses, activity status)
- **Rentals** (transactions with rental/return dates)
- **Payments** (financial records)
- **Stores & Staff** (locations and employees)

See [docs/domain_summary.md](docs/domain_summary.md) for detailed schema information.

---

## Scope
### In Scope
- Validation of **10 business requirements** (BR-01 to BR-10)
- Data integrity checks: foreign keys, constraints, NULL handling
- Business logic validation: rental/return dates, payment amounts, customer status
- Cross-table relationship verification

### Out of Scope
- UI testing (no application interface)
- API testing (no backend services)
- Performance/load testing
- Security testing

---

## Test Approach

### Test Strategy Types
- **Smoke Testing**: Quick validation of critical paths before deeper testing
- **Sanity Testing**: Focused checks on specific functionality areas
- **Regression Testing**: Full validation suite after schema changes or data updates

### Prioritization & Test Coverage
| Priority | Description | Test Types |
|----------|-------------|------------|
| **P1 (Critical)** | Direct impact on revenue/core transactions (e.g., BR-01, BR-02, BR-03) | Smoke + Sanity + Regression |
| **P2 (High)** | Affects reporting and content quality (e.g., BR-05, BR-06) | Smoke + Sanity + Regression |
| **P3 (Medium)** | Data quality and user experience issues (e.g., BR-07, BR-08) | Regression only |
| **P4 (Low)** | Audit/maintenance concerns (e.g., BR-09, BR-10) | Regression only |

See [docs/business_requirements.md](docs/business_requirements.md) for complete requirement details and acceptance criteria.  
See [docs/risks.xlsx](docs/risks.xlsx) for risk analysis and priority matrix.

---

## Tools & Technologies
- **Database**: PostgreSQL
- **Test Management**: TestRail (test case design, execution tracking)
- **Bug Tracking**: Jira (defect reporting with evidence)
- **Version Control**: GitHub
- **Queries**: SQL (SELECT, JOIN, aggregations)

---

## Repository Structure

```
/docs
├── business_requirements.md   # 10 business rules with priorities
├── domain_summary.md          # Database schema overview
└── risks.xlsx                 # Risk analysis and priority matrix

/test-cases
└── summary-reports/           # TestRail exports (test run reports, test case documents)

/bugs                          # Jira bug report PDFs exported from project
```

---

## Database Setup

This repository **does not include** any database dump/backup files to avoid licensing or distribution issues. To run the tests, you need to set up the **dvdrental / pagila** sample database in your own environment.

### Option A (Recommended): Pagila
1. Download the Pagila sample dataset files (schema + data) from from the Pagila repository.
2. Create an empty PostgreSQL database:
   ```bash
   createdb dvdrental_qa
   ```
3. Import the schema first, then the data:
   ```bash
   psql -d dvdrental_qa -f pagila-schema.sql
   psql -d dvdrental_qa -f pagila-data.sql
   ```

### Option B: dvdrental (Backup/TAR/SQL)
If you already have a `dvdrental` file in `.tar`, `.backup`, or `.sql` format, you can restore it into PostgreSQL.

1. Create an empty PostgreSQL database:
   ```bash
   createdb dvdrental_qa
   ```
2. Restore the database using your backup file:
   ```bash
   pg_restore -d dvdrental_qa <your_backup_file>
   ```

---

### Notes:
- Ensure that PostgreSQL is installed and running on your system before proceeding.
- For more details on setting up PostgreSQL and restoring databases, refer to the [PostgreSQL documentation](https://www.postgresql.org/docs/).


## How to Use This Repository

1. **Understand the Domain**: Start with [docs/domain_summary.md](docs/domain_summary.md) to learn the database structure
2. **Review Requirements**: Read [docs/business_requirements.md](docs/business_requirements.md) for business rules and priorities
3. **Check Risk Analysis**: Review [docs/risks.xlsx](docs/risks.xlsx) for risk-based prioritization
4. **Explore Test Cases**: Check `/test-cases/summary-reports/` for TestRail-exported test documentation and execution reports
5. **Review Defects**: See `/bugs/` folder for Jira bug report PDFs

---

## Evidence & Reports

- **Test Case Documentation**: Exported from TestRail, located in `/test-cases/summary-reports/` (Excel/PDF format)
- **Test Execution Reports**: Test run results and metrics available in `/test-cases/summary-reports/`
- **Bug Reports**: Jira bug report PDFs with defect details in `/bugs/` folder

For specific counts and metrics, refer to the report files in the respective directories.

---

## Key Learnings

1. **Business Requirements Drive Testing**: Translating business rules into testable SQL queries requires understanding both the domain and database schema
2. **Risk-Based Prioritization**: P1-P4 classification helps focus effort on high-impact areas (revenue, core transactions) before lower-priority checks
3. **SQL as a Testing Tool**: Complex scenarios (NULL handling, date logic, many-to-many relationships) can be validated efficiently with JOINs and aggregations
4. **Documentation is Critical**: Clear test cases and bug reports with SQL evidence make findings reproducible and actionable
5. **Database Constraints Matter**: Understanding foreign keys, unique constraints, and triggers is essential for effective data integrity testing

---

## Contact

**Name**: Emir Buğra Irmak  
**LinkedIn**: www.linkedin.com/in/emir-bugra-irmak-346018248  
**Email**: emirbugrairmak1905@gmail.com

---

*This is a practice project created for educational and portfolio purposes. The database schema is based on publicly available PostgreSQL sample datasets.*
