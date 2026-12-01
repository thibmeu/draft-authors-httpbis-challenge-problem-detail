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
  RFC9457:
  RFC9651:

informative:
  RFC8470:
  RFC8941:
  RFC9110:
  RFC9449:
  IANA-HTTP-PROBLEM-TYPES:
    title: "HTTP Problem Types"
    target: "https://www.iana.org/assignments/http-problem-types"
    author:
      - org: IANA
  PROBLEM-HEADER: I-D.nottingham-problem-header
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
a non-idempotent request can be safely retried after challenge completion.

--- middle

# Introduction

When a client requests a resource from an origin, that origin may require more
information from the client. The client may need to log in, solve a CAPTCHA, or
complete a proof of work. This creates issues when the request is non-idempotent.
For instance, a client makes a POST that charges a credit card. If the origin
challenges the client before applying the POST, how does the client know it can
safely retry ({{Section 9.2.2 of RFC9110}})?

Some responses already tell the client how to retry. A DPoP challenge asks for a
fresh proof with the supplied nonce ({{Section 9 of RFC9449}}). With 425 Too
Early, the client can retry after the TLS handshake ({{Section 5.2 of RFC8470}}).
Can an origin tell the client just as clearly when to retry after a challenge of
its own?

> **Editor's note:** There is a weird imbalance here. The client has sent a
> POST and may have discarded the form data. At the same time, the origin does
> not want to keep the request while the user solves the challenge.

# Proposed Problem Detail

An origin that has not applied the request can send the "Challenge Required"
problem detail (see {{iana}}) in the response body as `application/problem+json`
({{RFC9457}}), or in an HTTP header as proposed in {{PROBLEM-HEADER}}.

~~~ json
{
  "type": "https://todo.example/challenge-required",
  "title": "Challenge Required",
  "detail": "Please solve the CAPTCHA and retry the request.",
  "instance": "arbitrary-bytes"
}
~~~

The instance is optional, and it requires the origin to be able to re-derive the
"instance" label all through a given challenge time window. If the client intends
to replay the request, it should preserve the instance bytes. When set, the
client would replay the request only if it receives a Problem-Resolved header
for the origin. It is recommended that clients discard a given instance after 10
minutes. This does not imply they failed the origin challenge, or that the origin
is unresponsive.

`Problem-Resolved: "<instance>", ...` is a Structured Field List of Strings
({{RFC9651}}, which obsoletes {{RFC8941}}) that an origin sends when a given
problem is resolved.

# Security Considerations

1. Oracle attacks
   - Not a concern as existing bots are already able to tell.
2. Passing the instance around
   - For the site, alice.example could send the instance ID to bob.example, which
     would return it within Problem-Resolved. The instance should therefore be
     bound to the origin (and possibly more), without redirects.
   - For the client, there is no advantage.

# Privacy Considerations

1. Tracking across requests through a new mechanism (yay)
   - As an origin, I provide an instance ID at time t = 0 while storing the
     original request. At time t = 1, I send a Problem-Resolved. If the client
     is able to provide the request, I know it's the same client. That's the
     point of a challenge though.

# IANA Considerations {#iana}

The example URI is a placeholder for possible registration in the IANA HTTP
Problem Types registry {{IANA-HTTP-PROBLEM-TYPES}}.

--- back

# Thibault's Questions, Notes, and Observations

1. Could use a cookie for the instances of the challenge.
2. The introduction is really focused on CAPTCHA. It seems this goes beyond.
   Should we expand the scope? The current mechanism is not tied to CAPTCHA at
   all (beyond the problem detail definition).
3. Some previous work: {{PARTIAL-POST-REPLAY}}.
4. One thing we hope for with such a header, beyond user-visible benefits
   (clients and origins), is that it would facilitate measurements and further
   improve the ecosystem.

# Acknowledgments
{:numbered="false"}

TODO
