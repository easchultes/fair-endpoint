<!--
AUTHOR: Erik Schultes (ORCID: 0000-0001-8888-635X)
SESSION: Making MAC FAIR/Dec 9 webinar preparations (5)
DATE: 2026-12-08
URL: https://claude.ai/chat/84c1e521-7107-440a-8ba1-6229af4f0c08
CREATED_AT: P09/R09
DESCRIPTION: README of the public repository easchultes/fair-endpoint, the redirect target of the proposed w3id.org/fair-endpoint/ namespace.
-->

# FAIR Endpoint

A **FAIR Endpoint** is an endpoint that offers FAIR orchestration: it serves metadata records of digital objects under persistent identifiers, in machine-readable form, with their licence and access conditions stated, and it lists the operations it offers. The class is meant to be neutral about protocol. Each protocol binding is a subclass with its own profile. The first binding in development uses the Model Context Protocol (MCP), and serves nanopublication-based FAIR Digital Object records (np-FDOs, [npfdo-core](https://github.com/easchultes/npfdo-core)) to AI agents.

This repository will hold the specification, its vocabulary and its profiles (SHACL shapes published as np-FDO records).

## Status

Draft. At present this repository holds only this README and its licence. The specification text, the class and the profile for MCP endpoints follow after 9 December 2026. Nothing here is a standard or an endorsed document of any organisation. It is a personal implementation exercise by the author, offered for discussion, for example in the FDO Forum.

## Namespace

Requested: `https://w3id.org/fair-endpoint/` (terms under `https://w3id.org/fair-endpoint/terms/`). Until the w3id.org registration is merged, these IRIs do not resolve.

## Related

- np-FDO core specification: https://github.com/easchultes/npfdo-core
- FDO Architecture Specification v1.0 (FDO Forum): https://fairdo-org.github.io/fdo-architecture-spec

## Licence

Text and specifications: [CC BY 4.0](LICENSE).

## Contact

Erik Schultes, ORCID https://orcid.org/0000-0001-8888-635X, GitHub `easchultes`.
