# Activity review workflow

## Problem Framing
The user requested portable instructions for turning workspace activity into proposed documentation changes while preserving separation and human approval.

## Approach
The assistant authored one reusable workflow that locates the installed tool/configuration, preserves workspace origin and source classification, prepares reviewable changes and verifies only approved versions.

## Key Decisions
The collection owns instructions rather than a duplicate queue engine or private setup. Native adapters, exact installation pins and local source/account bindings remain separate dependencies.

## Outcome
The candidate skill is cataloged and included as a content-pinned snapshot in the owner-specific setup. Structural and portability validation do not establish native agent behavior or connected-source readiness.
