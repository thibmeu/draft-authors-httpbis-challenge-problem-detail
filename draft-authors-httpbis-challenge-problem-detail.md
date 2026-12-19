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
  HTTP: RFC9110
  HTTP-CACHE: RFC9111
  PROBLEM-DETAIL: RFC9457
  PROBLEM-HEADER: I-D.nottingham-problem-header
  STRUCTURED-HEADERS: RFC9651

informative:
  DPOP: RFC9449
  EARLY: RFC8470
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
  PRIVACYPASS-HTTP: RFC9577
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
({{Section 9.2.2 of HTTP}})? Similarly, if an OPTIONS request or a fetch with
`Accept: image/png` gets an HTML challenge page back, what is the client
supposed to do with it ({{Section 1 of PROBLEM-DETAIL}})?

Some responses already tell the client how to retry. A DPoP challenge asks for a
fresh proof with the supplied nonce ({{Section 9 of DPOP}}). With 425 (Too
Early), the client can retry after the TLS handshake ({{Section 5.2 of EARLY}}).
Can an origin similarly indicate that a request was challenged and subsequently
signal when that challenge has been resolved?

This document defines two origin-to-client signals: (1) the "Challenge Required"
problem detail ({{problem-detail}}) to indicate that a request was not applied,
and (2) the `Problem-Resolved` response header field ({{problem-resolved}}) to
indicate when a previously identified challenge instance has been resolved (for
example, so a client can update application state or dismiss a challenge UI).
{{fig-overview}} illustrates the boundary of these signals.

~~~aasvg
+--------+                                             +--------+
| Client |                                             | Origin |
+---+----+                                             +---+----+
    |                                                      |
    +--- HTTP request ------------------------------------>|
    |                                                      |
    |<== Challenge Required ===============================+
    |    Problem-Details (or application/problem+json)     |
    |      type="...challenge-required"                    |
    |      instance="/c/123" (optional)                    |
    |    (request was not and will not be applied)         |
    |                                                      |
    |    .--------------------------------------------.    |
    |    | Challenge interaction                      |    |
    |    '--------------------------------------------'    |
    |                                                      |
 .-- optional resolution signal (requires instance) ------------.
 |  |                                                      |    |
 |  |<== Problem-Resolved: "/c/123" =======================+    |
 |  |    (subsequent HTTP response; same origin)           |    |
 |  |                                                      |    |
 '--------------------------------------------------------------'
~~~
{: #fig-overview title="Challenge and resolution signals"}

An orthogonal approach is `Idempotency-Key` ({{IDEMPOTENCY-KEY}}), where the
client knows ahead of time that an endpoint supports idempotency keys and
attaches one so the origin can deduplicate retries of an applied request. Here,
the client has no knowledge that a challenge will occur, and the origin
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
({{Section 11 of HTTP}}, {{Section 15.5.2 of HTTP}}), including
challenge-based schemes such as Privacy Pass ({{PRIVACYPASS-HTTP}}). Where both client
and origin support an HTTP authentication scheme, 401 and `WWW-Authenticate`
provide a direct mechanism for issuing and answering challenges.

While a 401 response indeed indicates that the request was not applied, many
deployments use an interstitial or widget and set a clearance cookie
on completion. "Challenge Required" lets them signal that the request was
not applied without defining a new authentication scheme.

## Conventions and Definitions

{::boilerplate bcp14-tagged}

This document uses the following terminology from {{Section 3 of STRUCTURED-HEADERS}} to
specify syntax and parsing: List and String.

# "Challenge Required" Problem Detail {#problem-detail}

"Challenge Required" indicates that the client needs to complete
a challenge before the origin can process the request. An origin can send it in
the `Problem-Details` header field ({{PROBLEM-HEADER}}) or as
`application/problem+json` ({{PROBLEM-DETAIL}}).

An origin MUST NOT send "Challenge Required" unless it knows that the request
was not applied, even in part, and will not be applied.

An origin can include an `instance` member ({{Section 3.1.5 of PROBLEM-DETAIL}})
to identify the challenge ({{problem-resolved}}).

For example, the problem detail can be presented as follows:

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

A problem detail qualifies the response's status code ({{Section 1 of PROBLEM-DETAIL}}). Multiple hops on the response path cannot each add a separate
problem to the same "problem detail".

Responses carrying "Challenge Required" MUST include
`Cache-Control: no-store` ({{Section 5.2.2.5 of HTTP-CACHE}}) to prevent caches
from reusing a client's challenge for another request.

Even without `instance` or automatic replay, this problem detail is useful on
its own. Clients know the request was not applied, and tooling can distinguish
challenges from permanent errors.

# `Problem-Resolved` to Signal Challenge Resolution {#problem-resolved}

The `Problem-Resolved` response header field indicates that one or more
challenges have been resolved. Its value is a List of Strings, where each String
matches the `instance` of an earlier "Challenge Required" problem detail
({{problem-detail}}). Each `instance` MUST be an `absolute-URI` or an
`absolute-path` ({{Section 4.1 of HTTP}}).

An origin MUST NOT reuse an `instance` across distinct concurrent challenges
and MUST send it unchanged in `Problem-Resolved`. A client that processes
`Problem-Resolved` MUST ignore non-String items and MUST compare decoded
values as exact strings without URI normalization. It MUST ignore signals
from any origin other than the one that issued the challenge
({{Section 4.3.1 of HTTP}}), even after a redirect.

Responses carrying `Problem-Resolved` MUST include `Cache-Control: no-store`
to prevent caches from reusing a stale resolution signal. For example,
204 (No Content) is heuristically cacheable ({{Section 15.1 of HTTP}}).

`Problem-Resolved` does not instruct the client to retry or guarantee that
a subsequent request will succeed. {{replay}} discusses optional request
replay.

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
     flow are allowed, but the instance is bound to the challenged origin
     ({{Section 4.3.1 of HTTP}}) and possibly more. That binding does not
     follow redirects, and clients ignore `Problem-Resolved` values from other
     origins ({{problem-resolved}}).
3. False "not applied" signals
   - As required in {{problem-detail}}, an origin does not emit "Challenge
     Required" if the request might have been partially or fully applied, or
     clients could double-apply a non-idempotent request.
4. Re-evaluating subsequent and replayed requests
   - `Problem-Resolved` does not authorize a specific request payload or
     guarantee that a subsequent request will succeed. Receipt of
     `Problem-Resolved` does not exempt subsequent requests from the origin's
     normal WAF, authorization, and security checks.
5. Caching is not a security boundary
   - Sending `Cache-Control: no-store` prevents compliant caches from storing
     or sharing challenge responses and resolution signals, but it is not a
     security boundary. Origins MUST enforce the validity, expiration,
     client-binding, and replay-protection requirements of their chosen
     challenge mechanism independently of HTTP caching directives and
     `Problem-Resolved`.

# Privacy Considerations

1. Correlation via `instance` identifiers
   - An `instance` identifier links a challenged request to a subsequent
     `Problem-Resolved` response. If processing a matching `Problem-Resolved`
     value causes observable client behaviour, an origin might infer that the
     client retained state from an earlier challenge. Even without request
     replay, predictable or long-lived `instance` values could be misused to
     correlate client activity beyond the scope of a single challenge.
   - Origins SHOULD NOT embed persistent user identifiers in `instance` values
     or reuse them across unrelated sessions.
2. Lifetime, partitioning, and clearing
   - Clients that retain pending `instance` state SHOULD keep it short-lived,
     discarding entries once resolved, superseded, or expired.
   - Clients SHOULD partition pending `instance` state along the same
     boundaries as other site state (for example, top-level site storage
     partitioning in browsers) so that embedded origins cannot correlate
     activity across sites, and SHOULD clear pending `instance` state when
     cookies or site data are cleared.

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

> **Editor's note (bis):** There is a weird imbalance here. The client has sent a
> POST and may have discarded the form data. At the same time, the origin does
> not want to keep the request while the user solves the challenge. Moving
> buffering to the client avoids origin-side workarounds, though recomputing
> time-sensitive fields like timestamps remains a caveat.

A client that chooses to support automatic replay needs to retain the
request content until it receives the response. If the origin sends
"Challenge Required" with an `instance`, the client can buffer the request
keyed by the challenged origin and `instance`.

The client can replay the request only if a `Problem-Resolved` value matches
exactly one pending request, the entry is still valid, and local policy
permits retry. The client needs to remove the entry as part of matching it,
before sending the retry. This prevents a second signal from triggering
another replay.

Clients ought to discard buffered requests after 10 minutes, limit their
size, cap pending instances per origin, and cap replay attempts to avoid
loops and memory exhaustion.

> **Editor's note:** When replaying the buffered request, the client needs to
> carry the challenge completion state (such as a clearance cookie set during
> the challenge flow), or the origin will challenge the replayed request again.
> How browsers should attach updated cookies to a buffered request is an open
> question.

The example below uses 303 (See Other) ({{Section 15.4.4 of HTTP}}) to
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

{::comment}
The editor would also like to thank the following individuals (listed in alphabetical order) for feedback, insight, and implementation of this document -

Pending permission to acknowledge. Add to the list above once each has agreed.

Antun Jurkovic,
Watson Ladd,
Yunpeng Li,
Miguel de Moura,
Tommy Pauly,
Rim Vilgalys,
Benedikt Christoph Wolters
{:/comment}

# Changelog
{:numbered="false"}

RFC Editor: Please remove this section prior to publication.

draft-authors-httpbis-challenge-problem-detail-02

* Move `PROBLEM-HEADER` to normative, adopt BCP 14 keywords, and rename
  RFC references to readable names.
* Add an overview diagram in Section 1 and explain the relationship to HTTP
  authentication (401, `WWW-Authenticate`, Privacy Pass).
* Reframe Section 3 around `Problem-Resolved` with a same-origin example,
  require concurrent `instance` uniqueness, and move optional replay to
  Appendix A (using 303 in Figure 2).
* Clarify redirect visibility and `fetch()` limitations.
* Tighten `Cache-Control: no-store` and Security/Privacy Considerations.

draft-authors-httpbis-challenge-problem-detail-01

* Summarize existing challenge deployments and non-HTML request examples in the
  Introduction.
* Provide a placeholder problem type JSON URL on GitHub Pages for testing.
* Clarify client replay, non-dereferenceable `instance` URIs, chained proxies,
  and security considerations.

draft-authors-httpbis-challenge-problem-detail-00

* Initial version.

