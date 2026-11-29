# dkit

**SQL, understood completely.**

dkit is Datoria's SQL toolkit: one binary, built on a single parser, that every tool in the
suite shares. Today that's `dkit fmt`, our free SQL formatter, and `dkit lint`, our linter —
both parse your SQL completely across dozens of dialects (Snowflake, BigQuery, PostgreSQL,
T-SQL, Spark, DuckDB and more) and can give it back exactly as you wrote it: whitespace,
comments and casing included.

Install:

```
curl -fsSL https://datoria.ai/install.sh | sh
```

Windows (PowerShell):

```
irm https://datoria.ai/install.ps1 | iex
```

Learn more at [datoria.ai](https://datoria.ai).

## About this repo

dkit is closed source today. This repo exists for one purpose right now: **reporting issues**.
We may open source parts of dkit later — if and when we do, that code will land here.

## Reporting a problem

If the problem is about your project setup — a `dkit.json` that isn't doing what you expect, a
dbt project or file dkit doesn't seem to be picking up, a variable or include it can't resolve —
run this first:

```
dkit doctor
```

and paste its output into the issue. `doctor` is built for exactly this: a single report of
everything dkit understood, and failed to understand, about your project — every file that
didn't parse cleanly (with where it stopped), every include it couldn't resolve, every variable
it couldn't find a value for. Most setup and config issues are answered by its output alone.

If the problem is a `dkit fmt` or `dkit lint` bug — formatting that comes out wrong, or a lint
rule that fires (or doesn't) when it shouldn't — please include:

- a minimal, reproducible SQL snippet: trim it down to the smallest input that still shows the
  problem, rather than pasting a whole file from a real project
- the **dialect** you're using (the `dialect` in your `dkit.json`, or the `--dialect` flag)
- the **version** of dkit you're running (`dkit --version`)

An issue missing a snippet, dialect or version will usually just get asked for those before
anything else happens — including them up front gets to a fix faster.
