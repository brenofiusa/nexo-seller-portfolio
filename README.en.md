# NEXO Seller

![Breno Fiusa Lopes — IA, automação e software](assets/portfolio-identity.png)


Technical case study. [Português](README.md) · [English](README.en.md)

Commercial project developed with AI assistance. This repository contains a limited public presentation, not the commercial implementation.

## Problem

Help sellers prepare pre-sale and post-sale replies while reducing the risk of answering without sufficient information.

## Solution and goals

A Python/Django SaaS with PostgreSQL, Mercado Livre REST integrations and webhooks, LLM providers through OpenRouter and Tavily search. The workflow combines product knowledge, background processing, reply validation and human escalation.

Technologies: Python, Django, PostgreSQL, Supabase, Railway, OpenRouter, Tavily, APIs REST, Webhooks.

## Verified in source or artifacts

- Stores, products, knowledge and support history.
- Event reception and Mercado Livre OAuth/API integration.
- Persistent queue and a Django management-command worker.
- LLM adapters, contextual search and structured response contracts.
- Confidence/alignment validation, factual memory and human review.
- Railway web, worker and monitor deployment configuration.

## Simplified architecture

![Simplified architecture](docs/architecture-en.svg)

This is a conceptual responsibility diagram. It omits internal routes, operational settings and proprietary decision rules.

## Technical challenge

Coordinate events and tasks without duplicate sends, isolate store data and route unsupported answers for review.

## Learning in progress

API and LLM integration, persistent queues, error handling, structured contracts and responsible automation.

My role is that of a student organizing and developing projects with AI assistance. This case study does not establish independent mastery or sole authorship of all code.

## Current status and limits

Evolving. Code and historical reports record integrated support and cloud deployment. Current production operation was not queried in this audit; the initial README describes an earlier local phase.

Confidence and review controls reduce risk but do not eliminate hallucinations. This audit does not establish scale, general accuracy, continuous uptime or business results. No custom model training is claimed.

## Evidence scope

Reviewed on 25 November 2026 using local source, dependencies, tests and documentation. Historical test records are tied to their original versions. No new commercial API operations or business metrics are claimed. Tests performed during this portfolio preparation are documented in VALIDATION.md.

## Images and demonstration

The architecture diagram is the public visual. Customer screens and operational demonstrations are withheld because they may expose commercial data. No fictional UI is presented as a real screenshot.

## Intellectual property

No commercial source code, credentials, internal prompts, production configuration, customer data or original Git history is included. No open-source license is granted for the commercial product. Small generic code samples were omitted because they would not prove a product feature.

[Breno Fiusa Lopes](https://github.com/brenofiusa123) · [LinkedIn](https://www.linkedin.com/in/breno-fiusa-lopes-1513762bb/)

[Interactive case study](https://brenofiusa123.github.io/en/cases/nexo-seller.html)
