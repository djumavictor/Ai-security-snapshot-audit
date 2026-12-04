# Enterprise AI Security Snapshot Audit

**System:** AI Customer Support Assistant  
**Prepared by:** Victor Djuma  
**Overall risk:** Moderate

## Executive Summary

The assistant uses a large language model (LLM) to answer routine customer questions using the company FAQ and product catalog. It can shorten response times and help support staff give consistent answers. Prompt injection is the highest individual risk because a crafted message could steer the assistant away from approved behavior. This scenario-based audit rates overall risk Moderate and proposes controls for review before launch.

## System Overview

A customer submits a question. The assistant uses relevant FAQ and catalog information as context and returns a response. The FAQ supplies approved support guidance, and the catalog supplies product details. Customer questions are untrusted inputs. The model provider and version are unspecified in the assignment scenario.

## Threat Matrix

| Threat | Rating | Potential impact | Proposed response |
| --- | --- | --- | --- |
| Prompt injection | High | The assistant follows instructions embedded in a customer question or retrieved content. | Treat customer input and retrieved text as untrusted. Filter suspicious input and monitor responses for policy violations. |
| Data disclosure | Medium | The assistant exposes sensitive information from a source or submitted question. | Limit source access to approved content and check responses for sensitive information. |
| Data poisoning | Medium | Unauthorized or incorrect edits to the FAQ or catalog lead to misleading responses. | Restrict editing access, require review before publishing changes, and log updates. |

## Security Controls

- **Input validation:** Screen customer messages and retrieved content for suspicious instructions.
- **Output monitoring:** Check responses for sensitive information and policy violations before delivery.
- **Access control:** Give the assistant read-only access to approved resources and restrict who can edit them.
- **Audit logging:** Record security events and source changes with limited access and minimized sensitive data.

## Audit Conclusion

The overall scenario risk is **Moderate**. The qualitative ratings are Medium for confidentiality, Medium for integrity, and Low for availability given the limited scope of this scenario. Prioritize prompt filtering, expand monitoring coverage, schedule regular security reviews, and document control owners and review dates. Confirm control effectiveness before deployment. The ratings are based on the supplied scenario.

## AI Use Disclosure

AI-assisted tools were used to support the development of this project. All outputs were reviewed, validated, and edited by the student prior to submission. The student accepts responsibility for the accuracy and completeness of the final deliverables.
