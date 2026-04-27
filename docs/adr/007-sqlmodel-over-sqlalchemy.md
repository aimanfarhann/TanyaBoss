# ADR-007: SQLModel as ORM (over raw SQLAlchemy 2.0)

## Status
Accepted (2026-04-27)

## Context
FastAPI projects need an ORM. The two leading choices are SQLModel (Pydantic + SQLAlchemy, same author as FastAPI) and raw SQLAlchemy 2.0 (industry-standard, more verbose). Tortoise ORM and other async-first options exist but have smaller ecosystems.

## Decision
Use SQLModel for v1. Models are defined as SQLModel classes that double as Pydantic schemas where appropriate.

## Alternatives considered
- **SQLAlchemy 2.0 (raw)** — rejected for v1. Industry-standard and slightly stronger interview signal in isolation, but requires duplication: SQLAlchemy classes + Pydantic schemas for FastAPI. SQLModel collapses this. Since SQLModel is built on SQLAlchemy, the underlying skill transfers — answering "I used SQLModel which sits on SQLAlchemy 2.0" in interviews is honest and complete.
- **Tortoise ORM** — rejected. Async-native is nice, but smaller community, less Stack Overflow coverage, fewer interview signals.
- **Raw asyncpg + manual SQL** — rejected. Fastest possible runtime, but high maintenance cost; not worth it for this project's scale.

## Consequences
Less boilerplate, faster v1 build. SQLModel still wraps SQLAlchemy, so concepts (sessions, queries, joins) transfer cleanly. Trade: SQLModel's API surface is smaller; very advanced SQLAlchemy patterns may require dropping to raw SQLAlchemy underneath. Acceptable for v1.
