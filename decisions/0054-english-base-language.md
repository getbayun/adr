# ADR-0054: English as the base language, many interface languages

- Status: Accepted
- Date: 2026-12-26

## Context

The owner stated that the product is aimed at an English-speaking audience and should be multilingual. The prototype and the documents so far are in Polish.

## Decision

- Source texts of the interface, public documentation, code and API messages are in English.
- The interface is translatable from the start. No text is hard-coded in a widget.
- The first translation is Polish.
- The layout must handle text about 40% longer and right-to-left scripts.
- The API returns an error code, and the client picks the text.

## Options considered

- Polish first, then translation: faster for the owner, but all texts would have to be replaced later.

## Consequences

- Sorting and searching must consider the language of the content, not only of the interface.
- The language of the existing ADRs and the handoff remains to be decided before the repository is published.
- The product name must work in many languages.
