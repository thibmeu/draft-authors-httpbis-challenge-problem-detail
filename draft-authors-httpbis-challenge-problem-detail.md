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
  RFC9449:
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
a non-idempotent request was not applied and can be safely retried after
challenge completion.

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

> **Editor's note:** There is a weird imbalance here. The client has sent a
> POST and may have discarded the form data. At the same time, the origin does
> not want to keep the request while the user solves the challenge. Moving
> buffering to the client avoids origin-side workarounds, though recomputing
> time-sensitive fields like timestamps remains a caveat.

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
  completion, and redirects back. Unless the client cooperates, non-GET request
  bodies are lost on redirect.
- **Embedded widgets**: JavaScript or an iframe inside an application page runs
  an interactive puzzle or proof of work and returns an opaque token that the
  application submits with its own request. These do not wrap a single HTTP
  request, though a standard problem detail can still help telemetry and
  automated clients identify challenge interactions.

# Proposed Problem Detail

An origin that has not applied (and will not apply) a request can send the
"Challenge Required" problem detail (see {{iana}}) using the `Problem-Details`
HTTP header ({{PROBLEM-HEADER}}). It is defined as a problem detail
({{PROBLEM-DETAIL}}) and can also be carried as `application/problem+json`.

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

Challenges are commonly served as an HTML interstitial (e.g., 403 or 429), an
iframe, or a redirect (3xx) to a challenge page. In these cases the response
body is used by the challenge or ignored on redirect, so the `Problem-Details`
header is used. On a redirect, `Problem-Details` goes on the initial 3xx
response to the unapplied request, even if the client follows the redirect
with a GET and discards the original request body. Because a problem detail
qualifies the response's single HTTP status code ({{Section 1 of PROBLEM-DETAIL}},
{{Section 1 of PROBLEM-HEADER}}), chained proxies cannot present multiple
values.

Even without `instance` or automatic replay, this problem detail is useful on
its own. Clients know the request was not applied, and tooling can distinguish
challenges from permanent errors.

> **Editor's note:** RFC 9457 is framed around 4xx/5xx error responses, whereas
> DoS and WAF deployments often use 3xx redirects to a challenge page. We need
> to confirm whether carrying `Problem-Details` on 3xx responses is acceptable,
> and what recommended status code(s) to register (likely 403 or 429).

# Coordinating Replay with `Problem-Resolved`

> **Editor's note:** This could be split into its own document. Specifically,
> client's expected replay behaviour could be distinct from origin's sending
> a `Problem-Resolved` header.

The `instance` member is optional. It identifies which buffered request to
replay, which is useful when multiple challenges run concurrently (e.g., across
tabs or nested iframes) and for debugging and telemetry. Per
{{Section 3.1.5 of PROBLEM-DETAIL}}, its value is an opaque URI reference that does not
need to be dereferenceable (for instance, a relative path or an opaque
identifier such as a cookie value), as long as the origin can re-derive it
through the challenge window.

If the client intends to replay the request, it buffers the request keyed by
`instance` and replays it upon receiving a `Problem-Resolved` header with a
matching `instance` from the challenged origin. It is recommended that clients
discard a buffered instance after 10 minutes. This does not imply the challenge
failed or the origin is unresponsive. Clients should also bound buffered
request sizes, cap pending instances per origin, and cap replay attempts to
avoid loops and memory exhaustion. Both the challenge response and the
`Problem-Resolved` response should carry `Cache-Control: no-store`.

> **Editor's note:** When replaying the buffered request, the client needs to
> carry the challenge completion state (such as a clearance cookie set during
> the challenge flow), or the origin will challenge the replayed request again.
> How browsers should attach updated cookies to a buffered request is an open
> question.

`Problem-Resolved: "<instance>", ...` is a Structured Field List of Strings
({{RFC9651}}) that an origin sends when a given problem is resolved.

The challenge flow itself may involve redirects, including to a cross-origin
challenge host, before redirecting back to the challenged origin:

~~~aasvg
+--------+                       +--------------+ +-----------------+
| Client |                       | shop.example | | captcha.example |
+---+----+                       +------+-------+ +---------+-------+
    |                                   |                   |
    +--- POST /checkout --------------->|                   |
    |                                   |                   |
    |<-- 302 (Location:) ---------------+                   |
    | https://captcha.example/recaptcha |                   |
    | Problem-Details:                  |                   |
    |   type="...challenge...",         |                   |
    |   instance="/c/arbitrary-id"      |                   |
    |                                   |                   |
    +--- GET /recaptcha ----------------------------------->|
    |<-- 200 (solve challenge) -----------------------------+
    +--- POST /verify ------------------------------------->|
    |<-- 302 (Location:) -----------------------------------+
    | https://shop.example/cb?t=...     |                   |
    |                                   |                   |
    +--- GET /cb?t=... ---------------->|                   |
    |                                   |                   |
    |<-- 302 /checkout (fallback) ------+                   |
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
redirect (3xx for legacy clients), an aware client replays the buffered request
instead of following the fallback redirect.

> **Editor's note:** Browser integration has open questions around redirects,
> POST, `fetch()`, DOM/navigation lifecycles, updating cookies on replay,
> whether the 10-minute timeout is recommended, and whether flows that
> complete without an origin HTTP response also need a JS API.

# Security Considerations

1. Oracle attacks
   - Revealing whether a request was challenged or when a challenge is solved
     is not a new exposure: existing bots can already tell from interstitial
     HTML, vendor headers, and the post-challenge response.
2. Passing the instance around
   - For the site, alice.example could send the instance ID to bob.example, which
     would return it within Problem-Resolved. Redirects during the challenge
     flow are allowed, but the instance should be bound to the challenged origin
     (and possibly more), and that binding does not follow redirects.
   - For the client, there is no advantage.
3. False "not applied" signals
   - An origin should not emit this if the request might have been applied, or
     clients could double-apply a non-idempotent request.
4. Re-evaluating replayed requests
   - Origins should not implicitly trust a replayed request. Normal WAF and
     security checks still apply in case a client replays a different request.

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
6. Should we split "Challenge Required" from `Problem-Resolved`?

# Acknowledgments
{:numbered="false"}

TODO

# Changelog
{:numbered="false"}

RFC Editor: Please remove this section prior to publication.

draft-authors-httpbis-challenge-problem-detail-02

* Moving PROBLEM-HEADER to normative, and rename references to RFC9457 as
  PROBLEM-DETAIL for readability

draft-authors-httpbis-challenge-problem-detail-01

* Summarize existing challenge deployments and non-HTML request examples in the
  Introduction.
* Provide a placeholder problem type JSON URL on GitHub Pages for testing.
* Clarify client replay, non-dereferenceable `instance` URIs, chained proxies,
  and security considerations.

draft-authors-httpbis-challenge-problem-detail-00

* Initial version.

