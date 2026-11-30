# REST API Design Resources

## Knowledge

- [MDN: HTTP request methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods)
  Overview of every HTTP method, with the safe / idempotent / cacheable table. Use for: what a method promises and how it behaves.
- [MDN: PUT](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/PUT)
  Replace semantics, idempotency, 200/201/204 responses. Use for: PUT versus POST.
- [MDN: POST](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/POST)
  What POST does and why repeats can have extra effects. Use for: creating resources, retry duplicates.
- [MDN: PATCH](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/PATCH)
  Partial modification and why PATCH may not be idempotent. Use for: partial updates.
- [MDN: DELETE](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/DELETE)
  Success codes (200, 202, 204) and idempotent behavior. Use for: removing resources.
- [MDN: HTTP response status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
  Reference for every status code. Use for: choosing 2xx and 4xx codes.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)
  The standard behind method semantics. Use for: settling a precise question about what a method or code means.

- [Stripe: idempotent requests](https://docs.stripe.com/api/idempotent_requests)
  How a production API lets a client safely retry a POST with an idempotency key. Use for: retry-safe creation.

## Wisdom (Communities)

No community has been vetted yet. Gap: a moderated forum for API design critique.

## Gaps

- A vetted community for API design feedback.
- Guidance on idempotency keys and conditional requests (ETag / If-Match), left for a later lesson.
