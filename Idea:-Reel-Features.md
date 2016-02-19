## Session Handler

> **Type:** New Feature

Add a session handler to Reel, with a concurrent hash of hashes.

**Reference:** https://github.com/celluloid/reel/issues/173

---

## Multipart-form Parsing

> **Type:** New Feature

Add multipart-form parsing to the server-side in both http.rb and Reel which would depend on it, for handling file-uploads and other multipart form data.

**Reference:** https://github.com/celluloid/reel/issues/149

---

## Implement the `HTTP/2` protocol in Reel.

> **Type:** New Feature

Bring `Reel` up to the `HTTP/2` standard. We already implement the majority of the underlying behaviors expected by `HTTP/2` but are not taking advantage of all the [differences](https://en.wikipedia.org/wiki/HTTP/2#Differences_from_HTTP_1.1).

**Reference:**

* https://github.com/celluloid/reel/issues/184