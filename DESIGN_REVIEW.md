
# Enterprise MCP Architecture Design Review

**Assessment:** MCP Architecture Design Review  
**Architecture:** Centralized Enterprise MCP Platform  
**Organization:** Mid-Size Multi-Department Enterprise  
**Status:** Proposed Architecture

---

## 1. Architecture Overview and MCP Roles

The proposed architecture establishes a centralized Model Context Protocol (MCP) platform that allows Support, Engineering, Sales, and Data Science departments to securely access shared enterprise systems through AI applications.

The architecture follows MCP's host-client-server model:

- **Hosts:** Department-specific AI applications that manage LLM interactions, user consent, and connections to MCP servers.
- **Clients:** MCP client instances created and managed by each host. Each client maintains communication with a particular MCP server.
- **Servers:** Independent services that expose department-specific tools, resources, and prompts to authorized clients.

Each department can use its preferred AI application while following common enterprise security, integration, and governance standards.

A centralized API gateway provides request routing, authentication enforcement, rate limiting, and traffic management. It complements MCP but does not replace MCP clients or servers.

## 2. MCP Server Design

Two domain-oriented MCP servers are proposed to reduce integration duplication while maintaining clear responsibility boundaries.

### Server A: Business Operations MCP Server

**Consumers:** Support and Sales AI applications.

**Connected systems:** CRM, customer support platform, and internal knowledge base.

**Tools:**
- `search_customer`: Retrieve customer records based on authorized search criteria.
- `get_support_ticket`: Retrieve support ticket details and status.
- `create_support_ticket`: Create a support ticket with validated customer information.
- `get_sales_summary`: Retrieve authorized sales performance summaries.
- `prepare_refund`: Validate refund eligibility and prepare a proposed refund for review.

**Resources:**
- `crm://customers/{customer_id}` — Authorized customer information.
- `support://tickets/{ticket_id}` — Ticket details and history.
- `knowledge://support/policies` — Support policies and procedures.

**Prompts:**
- `customer_support_assistant` — Guides consistent customer support responses.
- `ticket_summary` — Produces structured summaries of support cases.
- `sales_insights` — Helps analyze authorized sales information.

**Justification:** Support and Sales share customer-related information and business workflows. Combining these capabilities in one domain server avoids duplicate CRM integrations while enforcing department-specific permissions.

### Server B: Engineering and Data MCP Server

**Consumers:** Engineering and Data Science AI applications.

**Connected systems:** GitHub, internal documentation, analytics databases, and approved data platforms.

**Tools:**
- `analyze_repository`: Inspect an authorized repository and summarize its structure.
- `search_code`: Search source code within permitted repositories.
- `get_pull_request`: Retrieve pull request information.
- `query_analytics`: Execute approved, read-only analytical queries.
- `generate_data_summary`: Produce summaries from authorized datasets.

**Resources:**
- `github://repositories/{repository_id}` — Repository metadata.
- `docs://engineering/standards` — Engineering standards and guidelines.
- `analytics://datasets/catalog` — Approved dataset catalog and descriptions.

**Prompts:**
- `code_review_assistant` — Guides structured code review.
- `repository_analysis` — Generates repository analysis reports.
- `data_analysis_assistant` — Helps interpret authorized analytical results.

**Justification:** Engineering and Data Science share technical knowledge and analytical infrastructure. Their integration requirements differ from business operations, so a separate server provides better security boundaries and independent scaling.

Both servers expose MCP tools, resources, and prompts through clearly defined schemas. Tool descriptions and input validation help clients understand the intended operations.

## 3. Transport Strategy

The architecture uses both supported standard transports according to deployment requirements.

**Streamable HTTP — Production**

Both enterprise MCP servers use Streamable HTTP because multiple department applications and remote users need access to shared services.

Benefits include:
- Centralized deployment and management.
- Secure HTTP-based communication.
- Compatibility with enterprise authentication infrastructure.
- Load balancing and horizontal scaling.
- Support for server-to-client communication when required.

Production endpoints are protected by TLS and enterprise authentication.

**STDIO — Local Development**

STDIO is used when developers run MCP servers locally for development, testing, and debugging.

The MCP client launches the server as a local subprocess and exchanges JSON-RPC messages through standard input and output.

This avoids exposing development servers over a network.

Production users do not depend on locally installed server processes.

## 4. Security and Access Control

Security is enforced at multiple layers.

**Authentication:**

Production HTTP connections use OAuth 2.1-compatible authorization with the enterprise identity provider. Access tokens identify the user and client application.

**Authorization and least privilege:**

Role-based and attribute-based access controls determine which tools, resources, and operations each user can access.

Examples:
- Support users can access customer support records but cannot access engineering repositories.
- Sales users can access approved CRM and sales information.
- Engineers can access authorized repositories and documentation.
- Data scientists can execute approved analytical queries but cannot access unrestricted production databases.

Every tool independently validates the user's identity, permissions, tenant, and requested operation. Hiding a tool from discovery is not considered an authorization control.

**Roots and scope boundaries:**

For protocol versions supporting Roots, clients provide approved filesystem roots to restrict local filesystem access. A server must validate every requested path against the permitted roots and must not treat roots as a replacement for operating-system permissions.

For newer protocol versions where Roots is deprecated, equivalent restrictions are enforced through explicit tool parameters, resource URIs, server configuration, and filesystem access controls.

**Secrets management:**

API keys, database credentials, and integration tokens are stored in a centralized secrets manager. Secrets are retrieved by server workloads using managed identities and are never embedded in prompts, source code, logs, or client-visible tool responses.

Credentials are rotated periodically, and access is audited.

## 5. Human Approval for High-Risk Workflows

The Business Operations MCP Server uses MCP elicitation for high-risk refund operations.

The workflow is:

1. The AI application calls `prepare_refund`.
2. The server verifies the customer's eligibility, refund amount, and applicable policy.
3. The server presents a structured approval request through elicitation.
4. The host displays the refund details to the authorized employee.
5. The employee can accept, decline, or cancel the request.
6. Only an accepted request proceeds to execution after server-side authorization and validation.
7. The server records the approval decision and execution result in the audit log.

The server never treats an AI-generated recommendation as authorization to issue a refund.

Elicitation is used only for non-sensitive confirmation data; passwords, API keys, and payment credentials are never requested through it.

For compatibility with earlier MCP versions, the implementation can support legacy Sampling where required, with client-side human review. Newer deployments should not depend on Sampling because it is deprecated in the 2026-07-28 specification.

## 6. Scalability and Performance

The platform is designed to scale independently as the number of departments, users, and integrations increases.

**Horizontal scaling:**

Each MCP server is deployed as multiple stateless application replicas behind a load balancer. Traffic can be distributed across healthy instances.

The 2026-07-28 MCP protocol is stateless at the protocol layer, which simplifies horizontal routing. Application state and long-running job information are stored in external services rather than local replica memory.

Legacy stateful protocol connections, where supported, require compatible session handling.

**Caching:**

A distributed cache stores frequently accessed, non-sensitive information such as knowledge-base articles, documentation, and dataset metadata.

Cache keys include tenant and authorization context to prevent cross-user or cross-department data leakage. Sensitive records and authorization decisions are not reused across users.

Cache expiration and invalidation policies ensure that updated information becomes available.

**Independent scaling:**

Business Operations and Engineering & Data servers scale independently based on workload.

Read-heavy operations can use additional replicas and optimized database read paths. Long-running analytical operations can use asynchronous job processing and return job references for status checks.

Rate limits and quotas prevent one department from exhausting shared infrastructure resources.

## 7. Observability and Operational Monitoring

Centralized observability is implemented using OpenTelemetry-compatible logs, metrics, and distributed traces.

The platform records:

- Request volume and response latency.
- Tool invocation success and failure rates.
- Authentication and authorization failures.
- Token usage and resource consumption.
- Cache hit rates and database latency.
- Server health, replica availability, and error rates.
- Human approval decisions and high-risk operation outcomes.

Each request includes a correlation identifier to connect activity across the gateway, MCP server, and downstream integrations.

Security audit events record the acting identity, requested operation, approval status, and outcome.

Sensitive information, access tokens, credentials, and unnecessary personal data are excluded or redacted from logs.

Operational teams use dashboards and alerts to identify performance degradation, unusual access patterns, service failures, and capacity constraints.

## 8. Architectural Risks and Mitigations

**Risk 1: Centralized gateway failure**

A failure in the shared gateway could interrupt access to multiple MCP servers.

**Mitigation:** Deploy redundant gateway instances across availability zones, configure health checks, and maintain tested failover procedures.

**Risk 2: Excessive permissions and data leakage**

A compromised AI application or incorrectly configured server could expose information across departments.

**Mitigation:** Apply least-privilege access, tenant isolation, per-tool authorization, short-lived credentials, and continuous audit monitoring.

**Risk 3: Shared infrastructure bottlenecks**

High traffic from one department could degrade service for others.

**Mitigation:** Use independent server replicas, department-level quotas, rate limiting, caching, and workload isolation.

**Risk 4: Integration and protocol compatibility**

Different AI clients and server implementations may support different MCP protocol versions or capabilities.

**Mitigation:** Maintain a tested compatibility matrix, version integrations, validate schemas, and introduce protocol upgrades through controlled testing.

## 9. Conclusion

The proposed architecture provides a unified and extensible MCP foundation for a multi-department enterprise.

Two domain-oriented MCP servers reduce duplicated integrations while preserving clear security boundaries. Streamable HTTP enables shared production access, while STDIO supports local development.

Centralized authentication, least-privilege authorization, human approval for sensitive operations, independent scaling, and distributed observability make the design suitable for enterprise adoption.

The platform can accommodate additional departments and MCP servers without requiring every AI application to implement its own integration infrastructure.

---

## References

1. MCP Architecture: https://modelcontextprotocol.io/specification/2024-11-05/architecture
2. MCP Specification Overview: https://modelcontextprotocol.io/specification/2026-07-28/basic
3. MCP Authorization: https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization
4. MCP Elicitation: https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation
5. MCP Transports: https://modelcontextprotocol.io/specification/2026-07-28/basic/transports
6. MCP Changelog: https://modelcontextprotocol.io/specification/2026-07-28/changelog
