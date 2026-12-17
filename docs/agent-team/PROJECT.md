<!-- agent-team 1.1.0; generated from portfolio-agent-operations -->
# Fables Preview Distribution

Purpose: Distribute Fables Android preview releases and update metadata without publishing private source.

Platform: public-distribution

Data classification: public binaries and update metadata only

## Canonical sources

- README.md
- godot-preview.json

## Project controls

- This repo is public. Never include private portfolio mappings, source, client context, signing keys or internal evidence.
- Release publication and replacement require task authorization. Preserve stable package/signing identity and owner-approved compatibility policy.
- Agent setup is documentation/configuration only; it does not publish or replace APKs.

## Architecture and development

Public distribution repository; source builds happen in their owning private development environment. Keep update metadata compatible with the installed client.

## QA

Check release metadata, reachable artifact links, checksums, version progression, package identity, certificate continuity and device upgrade behavior. Separate metadata validation from installation evidence.

Verification entrypoints (inspect current source and mandatory instructions first):

- Validate manifest JSON, release URLs, version metadata and published artifact checksums
- Verify update compatibility and install behavior using authorized device evidence

## Security operations

Protect release integrity and signing continuity. Never obtain secrets through this public repo or leak private build logs.

## Data and privacy

Only public release metadata and binaries belong here. Review generated documents for private paths, identifiers and cross-project information.

## Marketing and visual direction

Keep release names, download instructions, known limitations and preview status consistent. Do not label a preview as production.

## Initialization state

This setup defines operating responsibilities. It does not assert that the product is complete, secure, released, deployed or independently reviewed. Find actual task status in the canonical sources and current evidence.
