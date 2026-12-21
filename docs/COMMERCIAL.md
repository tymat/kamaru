# Commercial Offering Brainstorm

> Working notes for a potential commercial spin-off. This is not a product specification or public-facing FOSS documentation. Commercial brainstorming should remain here rather than shaping the public project narrative by default.

## Business direction

- Kamaru may eventually support a for-profit business alongside the open-source project.
- The anticipated model combines a complete FOSS implementation, an optional hosted service, and professional services.
- Self-hosted users can supply their own models and agent orchestration.
- Commercial offerings should use the same documented orchestration interface and runtime authorization model as other integrations.

## Hosted model and SaaS

- Offer an optional in-house fine-tuned model hosted by the company.
- Train the general model on the Kamaru DSL, representative access patterns, and safe behavior.
- Keep the runtime model-agnostic; the hosted orchestrator receives no hidden authorization bypass.
- Supply each customer's actual ontology and access-pattern definitions at runtime unless that customer explicitly chooses custom fine-tuning.
- Determine later whether the service is primarily hosted model access or a broader managed orchestration offering.
- Initial managed and self-hosted operation is single-node with announced maintenance windows. Do not imply HA, distributed coordination, rolling upgrades, or zero-downtime operation; those require separate future architecture and commercial/platform decisions.
- Offer optional future LLM-assisted audit interpretation and investigation built on the FOSS runtime's structured, machine-readable audit records. This is not a FOSS initial-release feature. The original audit evidence remains unchanged; interpretations are separate derived artifacts with their own authorization and provenance.

## Professional services

- Fine-tune models for individual enterprise customers.
- Help customers design, deploy, and operate their own self-hosted Kamaru and agent infrastructure.
- Provide fine-tuning tooling or scripts that can extract and prepare training datasets within the customer's own environment.
- Support customer-specific alignment rules, evaluation datasets, and behavioral requirements.
- Leave open whether fine-tuning and evaluation tooling will be FOSS, commercial, or a combination.

## Customer data and model governance

- Private ontologies, access patterns, and operational data require explicit customer authorization before use in fine-tuning.
- Customer data must not implicitly become training data for the general hosted model.
- Dataset extraction and training should be able to run within customer-controlled infrastructure.
- Customer-specific alignment and evaluation artifacts must remain separable from the general model offering.
- Ownership and licensing of extracted datasets, fine-tuned weights, evaluation results, and derived artifacts need explicit terms.
- Retention, deletion, tenant isolation, audit, and deployment requirements need further exploration.

## Open questions

- What exact functionality belongs to the FOSS project, hosted service, and professional-services engagements?
- Will customer-specific models be hosted by the company, delivered into customer infrastructure, or both?
- Who owns customer-specific fine-tuned weights and alignment artifacts?
- What isolation and evidence will enterprise customers require for dataset extraction and training?
- What support, deployment, upgrade, and observability services should be offered?
- How should the commercial brand relate to the Kamaru open-source project and its governance?
