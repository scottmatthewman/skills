# rails-delegated-roles

An AI skill for implementing role delegation in Rails using `delegated_type` instead of the Blob anti-pattern.

## What is this?

This skill provides guidelines for AI coding assistants when implementing user roles in Rails applications. It teaches
the use of `delegated_type` (Rails 6.1+) to create type-safe domain models where each role is its own model with its
own table, associations, and validations.

## Attribution

This is based on a lightning talk I gave at [LRUG](https://lrug.org/meetings/2026/february/) in 2026.

> **The Blob Must Die!**
>
> How we destroyed a 1,400-line User model using Rails' `delegated_type` and
> metaprogramming. When roles have their own data and associations, they deserve
> their own models.

## Usage

Install via [skills.sh](https://skills.sh) or copy `SKILL.md` to your project's skills directory.

## Files

- `SKILL.md` - The skill definition (consumed by AI agents)
- `README.md` - This file (human documentation)
