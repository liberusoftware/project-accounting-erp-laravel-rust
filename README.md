# Liberu Accounting ERP — Laravel Rust

> Production-ready accounting and ERP application for ledgers, banking, tax, expenses, approvals, and reporting.

Liberu Accounting ERP is the deployable accounting application built on the Liberu Laravel foundation. It combines ledger, invoicing, procurement, banking, tax, payroll, inventory, reconciliation, approvals, and reporting capabilities with Filament and Livewire surfaces.

[Laravel Filament reference](https://github.com/liberusoftware/project-accounting-erp-laravel-filament) · [Boilerplate reference](https://github.com/liberusoftware/project-boilerplate-laravel-filament) · [Liberu Software](https://liberusoftware.com)

## Overview

This repository is the Rust implementation track for Liberu Accounting ERP. It follows Liberu's Laravel-style modular application architecture while using a compiled Rust backend. The Rust application owns domain rules, persistence, authentication, tenancy, authorization, jobs, and web delivery.

The planned runtime is Rust stable with Tokio, Axum and Tower, SQLx or SeaORM, and the Inertia.js v3 server protocol. The existing Inertia React and Vue frontend specifications remain the presentation layer; this repository does not introduce a separate frontend architecture.

## Planned product scope

The following capabilities summarize the Laravel Filament reference application and describe the intended scope for this implementation:

- Double-entry general ledger, chart of accounts, journal entries, posting, period close, and reversals
- Invoices, bills, estimates, payments, sales orders, receipts, credits, and approval workflows
- Banking connections, reconciliation, exchange rates, multi-currency transactions, and financial statements
- Tax, payroll, HMRC integrations, fixed assets, inventory valuation, subscriptions, and recurring documents
- Filament admin and accounting panels with Livewire pages, tenancy, roles, permissions, audit trails, and settings
- API v1 endpoints, OpenAPI documentation, a typed PHP SDK, notifications, queues, backups, and observability
- Independently versioned modules installed into tracked `/modules` directories
- Independently versioned themes installed into tracked `/themes` directories with inheritance and safe fallback
- Architecture tests for manifests, dependency direction, package ownership, and presentation boundaries

## Module architecture

Product capabilities are intended to live in independent `module-*-laravel-rust` packages. The project repository composes those modules and owns host-specific configuration, application shell, migrations, and cross-module integration. Modules should depend on public contracts rather than on the host application.

## Repository status

This is a public project skeleton. The README records the product scope and intended runtime direction; application code, migrations, frontend assets, tests, and CI have not yet been added. The scope above is a plan, not a claim of implemented feature parity.

## References

- [Laravel Filament product reference](https://github.com/liberusoftware/project-accounting-erp-laravel-filament)
- [Liberu Boilerplate README](https://github.com/liberusoftware/project-boilerplate-laravel-filament/blob/main/README.md)
- [Liberu documentation](https://github.com/liberusoftware/documentation)
