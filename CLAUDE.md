# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **Databricks Asset Bundles (DABs)** demo project from Data & AI Summit 2023. It analyzes Medium blog posts written by Databricks Field Engineers, scraping metrics like clap counts and reading times.

## Architecture

The project consists of:
- **Delta Live Tables (DLT) Pipeline**: Ingests and processes CSV data containing Medium.com blog URLs
- **Databricks Workflow**: Two-task job that refreshes the DLT pipeline then runs a notebook report
- **CI/CD**: GitHub Actions workflows for QA (pull requests) and production (main branch) deployments

## Key Files

| File | Purpose |
|------|---------|
| `bundle.yml` | Main DABs configuration defining pipelines, jobs, and environments |
| `ingest.py` | DLT tables for raw ingestion and cleaning of Medium post data |
| `get_metrics.py` | DLT table that scrapes Medium.com for claps and reading time |
| `fe_medium_report.py` | Notebook report that visualizes the processed data |
| `data/fe_medium_posts_raw.csv` | Source data with Medium blog URLs |

## Environments

Defined in `bundle.yml`:
- **development** (default): Local development with development mode enabled
- **qa**: Deployed from pull requests to e2-demo-west workspace
- **production**: Deployed from main branch with Photon enabled and autoscaling

## Common Commands

```bash
# Validate bundle configuration
databricks bundle validate

# Deploy to development (default environment)
databricks bundle deploy

# Deploy to a specific environment
databricks bundle deploy -e qa
databricks bundle deploy -e production

# Run the workflow
databricks bundle run fe_medium_metrics

# Run with full refresh
databricks bundle run fe_medium_metrics --refresh-all
```

## CI/CD Workflows

- `.github/workflows/qa.yml`: Triggered on pull requests, deploys to QA environment
- `.github/workflows/prod.yml`: Triggered on push to main, deploys to production and runs pipeline

## Dependencies

- Databricks CLI (install via `databricks/setup-cli` action or manually)
- PySpark
- Delta Live Tables (`dlt` module)
- pandas, requests (for web scraping metrics)

## Data Flow

1. `medium_raw` (ingest.py): Reads CSV from DBFS, expects non-null links
2. `medium_clean` (ingest.py): Filters nulls, cleans author names
3. `medium_metrics` (get_metrics.py): Scrapes Medium.com for claps/reading time, joins with clean data
