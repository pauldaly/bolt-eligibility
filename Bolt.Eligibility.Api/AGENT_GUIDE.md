# Agent Guide for `bolt-eligibility`

This file provides high-level guidance for AI assistants and automated tools working in this repository.

## Project Identity

- Purpose: Evaluate eligibility for Bolt insurance products.
- Domain: Insurance eligibility rules and decisioning.

## Tech Stack

- .NET 10 (C#)
- Primary entrypoint project: `Bolt.Eligibility.Api`

## High-Level Rules for Agents

- Prefer minimal, well-scoped changes.
- Follow existing patterns in the codebase.
- Add or update tests when changing behavior.
- Avoid introducing new external dependencies without clear justification.

As the project evolves, this guide will be expanded with more specific rules, patterns, and domain knowledge.
