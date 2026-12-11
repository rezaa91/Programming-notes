# Self Contained System (SCS)

## Definition

A **Self-Contained System** is an architecture style that splits an application into several autonomous, vertically sliced systems. Each one is owned by a single team and contains its own:

- **UI** (web interface)
- **Business logic**
- **Data storage**

Core principles (from scs-architecture.org):

- **Autonomy:** each SCS can serve its users without synchronously calling other SCSs at runtime.
- **Single team ownership:** one team owns, builds and runs it.
- **Own UI and data:** nothing is shared with other SCSs, neither a database nor business code.
- **Asynchronous communication:** SCSs integrate via events/feeds. Where synchronous calls are unavoidable, they are kept to a minimum.
- **UI-level integration:** pages are composed with links, ESI or client-side includes.
- **Domain-sized, not service-sized:** an SCS covers a whole business domain end to end (e.g. "checkout" or "catalogue"), not a single capability within it. A large application is therefore split into only a handful of SCSs (roughly 5-25), where a microservice architecture might have hundreds of services. The size is set by what one team can own and what can work autonomously, not by lines of code.
- **Internals are free:** an SCS may be one deployable (modular monolith) or several microservices.

### Key terms

**Vertical slice**
- *Definition:* a unit that contains every layer of a feature (UI, logic, data), as opposed to a horizontal layer such as "the database tier" or "the frontend".
- *In SCS:* each SCS is a vertical slice of the application, so one team can change a feature end to end without coordinating with others.

**Transclusion**
- *Definition:* including content from another resource by reference instead of copying it. The content is fetched and inserted when the page is assembled.
- *In SCS:* one SCS's page embeds a fragment (e.g. a mini-cart) owned by another SCS, so no SCS calls another's backend.
- *Examples:* `<iframe>`, wiki template includes, ESI.

**ESI (Edge Side Includes)**
- *Definition:* an XML-like markup language for transclusion, resolved by a CDN or reverse proxy (Varnish, Akamai, Fastly) before the page reaches the browser.
- *In SCS:* the page contains `<esi:include src="http://cart-scs/mini-cart" />`. The edge fetches each fragment, caches it independently and stitches the page together. With `onerror="continue"`, a failed fragment doesn't break the page.

**Cross-cutting concerns**
- *Definition:* needs that apply across many parts of a system and belong to no single business capability, e.g. authentication, logging, caching, rate limiting, layout.
- *In SCS:* each SCS handles them itself where possible (e.g. validating tokens locally) so that there is no shared runtime dependency. Only unavoidable pieces, such as the identity provider and the edge layer, are shared.

**Eventual consistency**
- *Definition:* data copies in different places may briefly disagree, but converge once updates have propagated.
- *In SCS:* data from other SCSs is replicated asynchronously via events, so a local copy may be slightly stale.
