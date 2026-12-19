---
title: "HTTP Challenge Problem Details"
category: info
docname: draft-authors-httpbis-challenge-problem-detail-latest
submissiontype: IETF
consensus: false
v: 3
area: "Web and Internet Transport"
workgroup: "HTTP"
venue:
  group: "HTTP"
  type: "Working Group"
  mail: "ietf-http-wg@w3.org"
  arch: "https://lists.w3.org/Archives/Public/ietf-http-wg/"
  github: "thibmeu/draft-authors-httpbis-challenge-problem-detail"
  latest: "https://thibmeu.github.io/draft-authors-httpbis-challenge-problem-detail/draft-authors-httpbis-challenge-problem-detail.html"

author:
  - fullname: Thibault Meunier
    organization: Cloudflare
    email: ot-ietf@thibault.uk

normative:
  PROBLEM-DETAIL: RFC9457
  PROBLEM-HEADER: I-D.nottingham-problem-header
  RFC9651:

informative:
  RFC8470:
  RFC9110:
  RFC9111:
  RFC9449:
  RFC9577:
  FETCH:
    title: "Fetch Standard"
    target: "https://fetch.spec.whatwg.org/"
    author:
      - org: WHATWG
  IANA-HTTP-PROBLEM-TYPES:
    title: "HTTP Problem Types"
    target: "https://www.iana.org/assignments/http-problem-types"
    author:
      - org: IANA
  IDEMPOTENCY-KEY: I-D.ietf-httpapi-idempotency-key-header
  PARTIAL-POST-REPLAY:
    title: "Partial POST Replay"
    target: "https://github.com/HTTPWorkshop/workshop2019/blob/main/talks/frindell-partialpostreplay.pdf"
    author:
      - fullname: Alan Frindell
    date: April 2019
...

--- abstract

This document proposes the "Challenge Required" problem detail for cases where
an origin requires a client to complete an interactive or automated challenge
before a request can be processed. It allows the origin to tell the client that
a request was not applied and will not be applied. It also defines the
`Problem-Resolved` response header field to signal when a specific challenge
instance has been resolved.

--- middle

# Introduction

When a client requests a resource from an origin, that origin may require more
information from the client. The client may need to log in, solve a CAPTCHA, or
complete a proof of work. This creates issues when the request is non-idempotent.
For instance, a client makes a POST that charges a credit card. If the origin
challenges the client before applying the POST, how does the client know
whether the request was applied, or if it can safely retry
({{Section 9.2.2 of RFC9110}})? Similarly, if an OPTIONS request or a fetch with
`Accept: image/png` gets an HTML challenge page back, what is the client
supposed to do with it ({{Section 1 of PROBLEM-DETAIL}})?

Some responses already tell the client how to retry. A DPoP challenge asks for a
fresh proof with the supplied nonce ({{Section 9 of RFC9449}}). With 425 Too
Early, the client can retry after the TLS handshake ({{Section 5.2 of RFC8470}}).
Can an origin tell the client just as clearly when to retry after a challenge of
its own?

An orthogonal approach is `Idempotency-Key` ({{IDEMPOTENCY-KEY}}), where the
client knows ahead of time that an endpoint supports idempotency keys and
attaches one so the origin can deduplicate retries of an applied request. Here,
the client has no foreknowledge that a challenge will occur, and the origin
signals that the request was never applied in the first place.

## Existing Challenge Deployments

Today's challenge deployments vary widely across vendors and platforms, with no
standard signal for clients:

- **Inline HTML/JS interstitials**: the proxy or WAF returns an HTML challenge
  page using varying status codes (200, 202, 403, 405, or 429) and
  vendor-specific headers or body markers, sets a clearance cookie on
  completion, and reloads the page. Non-GET requests and non-browser clients
  (`fetch()`, mobile apps, APIs) are handled inconsistently. Some bounce the
  original POST back through the client in a signed, encrypted blob, some rely
  on vendor-specific client SDKs to intercept and retry, and others drop the
  POST body or fail non-GET requests.
- **Redirect-based interstitials**: the origin or WAF returns a 3xx redirect
  (often cross-origin) to a challenge page, sets a clearance cookie on
  completion, and redirects back. A redirect that changes POST to GET drops
  the request content. A 307 or 308 can forward it to the challenge provider.
- **Embedded widgets**: JavaScript or an iframe inside an application page runs
  an interactive puzzle or proof of work and returns an opaque token that the
  application submits with its own request. These do not wrap a single HTTP
  request, though a standard problem detail can still help telemetry and
  automated clients identify challenge interactions.

## Relationship to HTTP Authentication

HTTP already defines a challenge-response framework using the 401
(Unauthorized) status code and the `WWW-Authenticate` header field
({{Section 11 of RFC9110}}, {{Section 15.5.2 of RFC9110}}), including
challenge-based schemes such as Privacy Pass ({{RFC9577}}). Where both client
and origin support an HTTP authentication scheme, 401 and `WWW-Authenticate`
provide a direct mechanism for issuing and answering challenges.

A 401 response already indicates that the request was not applied. Many
deployments instead use an interstitial or widget and set a clearance cookie
on completion. "Challenge Required" lets them signal that the request was
not applied without defining a new authentication scheme.

# Proposed Problem Detail {#problem-detail}

An origin must only send the "Challenge Required" problem detail (see {{iana}})
when it knows the request was not applied, even in part, and will not be
applied. It can send the problem detail in the `Problem-Details` header field
({{PROBLEM-HEADER}}) or as `application/problem+json` ({{PROBLEM-DETAIL}}).
The field below is wrapped for readability.

~~~ http
Problem-Details: type="https://todo.example/challenge-required",
  title=%"Challenge Required",
  instance="/c/arbitrary-id"
~~~

~~~ json
{
  "type": "https://todo.example/challenge-required",
  "title": "Challenge Required",
  "detail": "Please solve the CAPTCHA and retry the request.",
  "instance": "/c/arbitrary-id"
}
~~~

For testing purposes, a publicly accessible placeholder URL is available at
<https://thibmeu.github.io/draft-authors-httpbis-challenge-problem-detail/challenge-required.json>.

403 (Forbidden) is generally appropriate for "Challenge Required". An origin
might use 429 (Too Many Requests) when rate limiting, or 303 (See Other) to
redirect a POST to a challenge page retrieved with GET.

Challenges are commonly served as an HTML interstitial, an iframe, or a redirect
(3xx) to a challenge page. In these cases the response body is used by the
challenge or ignored on redirect, so the `Problem-Details`
header is used. On a redirect, `Problem-Details` goes on the initial 3xx
response to the unapplied request, even if the client follows the redirect
with a GET. This assumes a client that can inspect intermediate responses.
Browser scripts using `fetch()` ({{FETCH}}) see only the final response when
following redirects automatically. With `redirect: "manual"`, the redirect
response is opaque. Neither mode exposes fields on the redirect to script.

A problem detail qualifies the response's status code ({{Section 1 of PROBLEM-DETAIL}},
{{Section 1 of PROBLEM-HEADER}}). Chained proxies cannot each add a separate
problem to the same `Problem-Details` dictionary.

Responses carrying "Challenge Required" must include
`Cache-Control: no-store` ({{Section 5.2.2.5 of RFC9111}}) to prevent caches
from reusing a client's challenge for another request.

Even without `instance` or automatic replay, this problem detail is useful on
its own. Clients know the request was not applied, and tooling can distinguish
challenges from permanent errors.

# Signalling Challenge Resolution with `Problem-Resolved`

`Problem-Resolved: "<instance>", ...` is a Structured Field List of Strings
({{Section 3 of RFC9651}}) that an origin sends to signal that one or more
challenges identified by `instance` have been resolved.

The optional `instance` member identifies a particular challenge
({{Section 3.1.5 of PROBLEM-DETAIL}}). It need not be dereferenceable. For example,
if a client has two challenges pending across tabs, a successful response to
`/verify` alone does not tell it which challenge was resolved. Repeating the
`instance` in `Problem-Resolved` does.

`Problem-Resolved` only signals that a particular challenge has been resolved.
It neither instructs the client to retry nor guarantees that a subsequent
request will succeed. {{replay}} discusses optional request replay.

An origin that signals resolution must use an absolute URI or an absolute
path for `instance` and repeat that value unchanged in `Problem-Resolved`.
The client compares the strings exactly. It must ignore signals from any
origin other than the one that issued the challenge
({{Section 4.3.1 of RFC9110}}), even after a redirect.

Responses carrying `Problem-Resolved` must also include
`Cache-Control: no-store`. Otherwise, a cache could reuse a stale resolution
signal. For example, 204 (No Content) is heuristically cacheable
({{Section 15.1 of RFC9110}}).

## Same-Origin Example Without Replay

In a same-origin flow without redirects or request buffering, a browser script
or other client can read both `Problem-Details` and `Problem-Resolved`
directly. First, the client requests a resource and receives a 403 challenge:

~~~ http-message
GET /items HTTP/1.1
Host: shop.example
~~~

~~~ http-message
HTTP/1.1 403 Forbidden
Cache-Control: no-store
Content-Type: text/html
Problem-Details: type="https://todo.example/challenge-required"
Problem-Details: instance="/c/arbitrary-id"

<!doctype html>...
~~~

After completing the challenge, the client submits the verification request to
the same origin and receives `Problem-Resolved` on a 204 response:

~~~ http-message
POST /verify HTTP/1.1
Host: shop.example
Content-Type: application/json
Content-Length: 19

{"solution": "..."}
~~~

~~~ http-message
HTTP/1.1 204 No Content
Cache-Control: no-store
Set-Cookie: clearance=...
Problem-Resolved: "/c/arbitrary-id"
~~~

The client now knows that challenge `"/c/arbitrary-id"` has been resolved and
can choose whether to issue a new GET `/items` request or update application
state.

# Security Considerations

1. Oracle attacks
   - Revealing whether a request was challenged or when a challenge is solved
     is not a new exposure: existing bots can already tell from interstitial
     HTML, vendor headers, and the post-challenge response.
2. Passing the instance around
   - For the site, alice.example could send the instance ID to bob.example, which
     would return it within `Problem-Resolved`. Redirects during the challenge
     flow are allowed, but the instance must be bound to the challenged origin
     ({{Section 4.3.1 of RFC9110}}) and possibly more. That binding does not
     follow redirects, and clients must ignore `Problem-Resolved` values from
     other origins.
   - For the client, there is no advantage.
3. False "not applied" signals
   - An origin must not emit "Challenge Required" if the request might have
     been partially or fully applied, or clients could double-apply a
     non-idempotent request.
4. Re-evaluating subsequent and replayed requests
   - `Problem-Resolved` does not authorize a specific request payload or
     guarantee that a subsequent request will succeed. Origins should not
     implicitly trust a replayed request. Normal WAF, authorization, and
     security checks still apply in case a client replays a different request.
5. Caching and single-use enforcement
   - Sending `Cache-Control: no-store` prevents compliant caches from storing
     or sharing challenge responses and resolution signals, but it is not a
     security boundary. Origins must enforce single-use consumption, challenge
     expiry, and per-client validation server-side.

# Privacy Considerations

1. Tracking across requests through a new mechanism (yay)
   - As an origin, I provide an instance ID at time t = 0 while storing the
     original request. At time t = 1, I send a Problem-Resolved. If the client
     is able to provide the request, I know it's the same client. That's the
     point of a challenge though.
   - Pending instances should be partitioned like other site state and cleared
     when cookies or site data are cleared.

# IANA Considerations {#iana}

The example URI is a placeholder for possible registration in the IANA HTTP
Problem Types registry {{IANA-HTTP-PROBLEM-TYPES}}. For testing purposes, a
temporary placeholder JSON is hosted on GitHub Pages at
<https://thibmeu.github.io/draft-authors-httpbis-challenge-problem-detail/challenge-required.json>.
If `Problem-Resolved` remains in this document, it will also need registration
in the HTTP Field Name Registry.

--- back

# Optional Request Replay {#replay}

> **Editor's note:** This appendix could be split into its own document.
> TODO: Who retries the request? If the user or application resubmits a
> POST, how does the browser know to discard its buffered copy?

> **Editor's note:** There is a weird imbalance here. The client has sent a
> POST and may have discarded the form data. At the same time, the origin does
> not want to keep the request while the user solves the challenge. Moving
> buffering to the client avoids origin-side workarounds, though recomputing
> time-sensitive fields like timestamps remains a caveat.

A client that chooses to support automatic replay needs to retain the
request content until it receives the response. If the origin sends
"Challenge Required" with an `instance`, the client can buffer the request
keyed by the challenged origin and `instance`.

The client may replay the request only if a `Problem-Resolved` value matches
exactly one pending request, the entry is still valid, and local policy
permits retry. The client must remove the entry as part of matching it,
before sending the retry. This prevents a second signal from triggering
another replay.

Clients should discard buffered requests after 10 minutes, limit their
size, cap pending instances per origin, and cap replay attempts to avoid
loops and memory exhaustion.

> **Editor's note:** When replaying the buffered request, the client needs to
> carry the challenge completion state (such as a clearance cookie set during
> the challenge flow), or the origin will challenge the replayed request again.
> How browsers should attach updated cookies to a buffered request is an open
> question.

The example below uses 303 (See Other) ({{Section 15.4.4 of RFC9110}}) to
redirect the client to a challenge provider and back. As in {{problem-detail}},
the client needs access to intermediate responses to see both fields.

~~~aasvg
+--------+                       +--------------+ +-----------------+
| Client |                       | shop.example | | captcha.example |
+---+----+                       +------+-------+ +---------+-------+
    |                                   |                   |
    +--- POST /checkout --------------->|                   |
    |                                   |                   |
    |<-- 303 (Location:) ---------------+                   |
    | https://captcha.example/recaptcha |                   |
    | Cache-Control: no-store           |                   |
    | Problem-Details:                  |                   |
    |   type="...challenge...",         |                   |
    |   instance="/c/arbitrary-id"      |                   |
    |                                   |                   |
    +--- GET /recaptcha ----------------------------------->|
    |<-- 200 (solve challenge) -----------------------------+
    +--- POST /verify ------------------------------------->|
    |<-- 303 (Location:) -----------------------------------+
    | https://shop.example/cb?t=...     |                   |
    |                                   |                   |
    +--- GET /cb?t=... ---------------->|                   |
    |                                   |                   |
    |<-- 302 /checkout (fallback) ------+                   |
    | Cache-Control: no-store           |                   |
    | Set-Cookie: clearance=...         |                   |
    | Problem-Resolved:                 |                   |
    |   "/c/arbitrary-id"               |                   |
    |                                   |                   |
    +--- POST /checkout (replay) ------>|                   |
    |<-- 200 OK ------------------------+                   |
    |                                   |                   |
~~~
{: title="Cross-origin redirect challenge and replay"}

If the completion response includes both `Problem-Resolved` and a fallback
redirect (3xx for legacy clients), a client that buffered the request and
chooses to replay it does so instead of following the fallback redirect.

> **Editor's note:** Browser integration has open questions around redirects,
> POST, `fetch()`, DOM/navigation lifecycles, updating cookies on replay,
> whether the 10-minute timeout is recommended, and whether flows that
> complete without an origin HTTP response also need a JS API.

# Thibault's Questions, Notes, and Observations

1. Could use a cookie for the instances of the challenge.
2. How should a replayed request carry the clearance cookie (or other state)
   set during the challenge flow without surprising browser replay semantics?
3. The introduction is really focused on CAPTCHA. It seems this goes beyond.
   Should we expand the scope? The current mechanism is not tied to CAPTCHA at
   all (beyond the problem detail definition).
4. Some previous work: {{PARTIAL-POST-REPLAY}}.
5. One thing we hope for with such a header, beyond user-visible benefits
   (clients and origins) and cross-vendor compatibility, is that it would
   facilitate measurements and further improve the ecosystem.

# Acknowledgments
{:numbered="false"}

TODO

# Changelog
{:numbered="false"}

RFC Editor: Please remove this section prior to publication.

draft-authors-httpbis-challenge-problem-detail-02

* Moving PROBLEM-HEADER to normative, and rename references to RFC9457 as
  PROBLEM-DETAIL for readability.
* Explain relationship to HTTP authentication (401, `WWW-Authenticate`, and
  Privacy Pass).
* Reframe Section 3 around signalling challenge resolution with
  `Problem-Resolved`, move replay guidance to an appendix, and add a
  same-origin GET -> 403 -> 204 example without replay.
* Clarify intermediate redirect visibility, `fetch()` limitations including
  opaque manual redirects, and use 303 in Figure 1 where POST to GET
  conversion is intended.
* Strengthen `Cache-Control: no-store`, non-application, and origin-binding
  requirements, and distinguish HTTP caching from origin-side single-use
  enforcement.

draft-authors-httpbis-challenge-problem-detail-01

* Summarize existing challenge deployments and non-HTML request examples in the
  Introduction.
* Provide a placeholder problem type JSON URL on GitHub Pages for testing.
* Clarify client replay, non-dereferenceable `instance` URIs, chained proxies,
  and security considerations.

draft-authors-httpbis-challenge-problem-detail-00

* Initial version.

