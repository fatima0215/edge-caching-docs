
# Understanding Content Delivery Networks

A content delivery network (CDN) is a system of geographically distributed servers that deliver web content to users while reducing latency and the load on origin servers.

## How a CDN works

### Origin server

An origin server acts as the authoritative source of content, such as HTML documents, images, videos, and application data.

### Edge server

An edge server is part of a CDN and is positioned strategically to deliver content to users with reduced latency.

When a client requests content, the CDN routes the request to an appropriate edge server. If a valid cached response is available, the edge server can serve it without contacting the origin. Otherwise, it may retrieve or revalidate content from the origin, depending on its caching configuration.

## Why edge caching reduces latency

Data transmitted through optical fiber travels at approximately two-thirds the speed of light. Delivering cached content from an edge server closer to the user reduces the physical distance that data must travel.

For example, an 8,600 km fiber path introduces approximately 86 ms of round-trip propagation delay before accounting for routing, processing, and queuing delays.

Edge caching also reduces the number of requests reaching the origin, helping alleviate server load during periods of high traffic.

## Cache behavior

### Cache hit

A cache hit occurs when a cache can satisfy a request using a stored response. This typically eliminates the need to retrieve content from the origin, reducing latency and origin load.

Under certain configurations, a cache can also serve stale content while revalidating it in the background.

### Cache miss

A cache miss occurs when the requested response is not available in the cache. The request may be forwarded to another cache layer or to the origin.

If the returned response is cacheable, the edge server can store it for future requests while delivering the response to the client.

### Time to live (TTL)

Time to live (TTL) determines how long a cached response remains fresh. Fresh responses can generally be served without contacting the origin, subject to applicable caching directives.

A response may be evicted before its TTL expires. Similarly, an expired response may remain stored but require revalidation before reuse.

## HTTP caching headers

Origin servers can communicate caching policies through HTTP response headers.

| Directive | Purpose |
| --- | --- |
| `Cache-Control: max-age=N` | Defines freshness lifetime in seconds. |
| `Cache-Control: s-maxage=N` | Defines freshness lifetime for shared caches, overriding `max-age`. |
| `Cache-Control: no-store` | Instructs caches not to store the response. |
| `Cache-Control: no-cache` | Requires validation before reusing a stored response. |
| `Cache-Control: private` | Prevents shared caches from storing the response. |
| `Expires` | Specifies an absolute expiration date and time. |

CDN configurations can also influence caching behavior and override origin-provided freshness policies.

## Cache revalidation

When a cached response becomes stale, the cache does not necessarily need to download the entire response again.

It can send a conditional request using an existing validator:

- `If-None-Match` uses an ETag.
- `If-Modified-Since` uses a Last-Modified timestamp.

If the content has not changed, the origin can return `304 Not Modified`. The cache can then update the stored response's metadata and freshness information without downloading the response body again.

## Choosing an appropriate TTL

A longer TTL generally increases cache reuse and reduces origin requests but may delay the visibility of content updates.

A shorter TTL allows more frequent freshness checks but may increase origin traffic.

The appropriate TTL depends on how frequently content changes and how important immediate updates are to the application.

## Further reading

- [Fastly: Controlling caching](https://www.fastly.com/documentation/guides/full-site-delivery/caching/controlling-caching/)
- [MDN: HTTP caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching)

