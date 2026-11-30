# Notes

## What the learner already knows

- Has built small Python web applications and understands basic frontend-backend communication.
- Has sent HTTP requests, worked with JSON responses, and used APIs in small projects.
- Has basic knowledge of REST resources and URI design (O1).

## What the learner does not know yet

- Is unsure when to use GET, POST, PUT, and PATCH for different API operations.
- Does not fully understand idempotency or why repeating a PUT request differs from repeating a POST request.
- Has not learned how to design consistent API error responses (O3).

## Tutor working notes

- Lesson 0001 (O2: methods and status codes, 30 min) written; it targets M1 (section 3) and M2 (section 6). Nothing yet shows whether they have been corrected, so wait for the quiz.
- Not yet taught: idempotency keys, 401/403, 405 in depth, 3xx and 5xx, error response bodies (O3).
- No vetted community for API design feedback yet; the learner has not said whether they want one.

## Where the learner tends to get stuck

- Assumes POST and PUT are interchangeable because both send data to the server (M1).
- Thinks HTTP 200 should be returned whenever a request successfully reaches the server (M2).
- Struggles to choose the appropriate HTTP method and status code for real-world API scenarios.
