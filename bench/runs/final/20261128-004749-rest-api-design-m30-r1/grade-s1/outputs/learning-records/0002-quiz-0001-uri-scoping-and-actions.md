# URIs: counting segments is solid, but actions and owner scoping still slip

On quiz 0001 the learner correctly counted the path segments in `/users/15/orders/72`. They chose a URI with the method in the path (`/post-or-put-book/42`, M1) and answered `/orders` where `/users/15/orders` was needed, so a nested, scoped collection is still shaky (O1).

**Evidence:** quiz 0001, submission s1, items q1, q2 and q3.

**Implications:** Revisit that a URI names a resource and its place under a parent, while the HTTP method carries the action. This links to the open POST/PUT confusion (M1) ahead of O2.
