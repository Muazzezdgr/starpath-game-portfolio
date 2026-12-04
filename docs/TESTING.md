# Testing strategy

StarPath uses multiple testing layers to validate puzzle content, gameplay interactions, and performance.

## Unit tests

Custom unit tests cover:
- The 200-level game set
- Daily puzzle data covering one year
- Level generation and solvability checks

## End-to-end tests

Playwright is used for end-to-end testing of application flows.

## Performance tests

Performance tests simulate lower-end phone hardware to help identify rendering and interaction bottlenecks.

## Key validation scenarios

| Scenario | Validation focus |
|---|---|
| Generated puzzle | The level is solvable |
| Rapid arrow taps | Correct target selection |
| Board zoom | Rendering and interaction responsiveness |
| Tablet portrait mode | Layout behavior |
| Device language | Turkish / English selection |
| Light and dark themes | Visual presentation |

This document summarizes the testing approach. It does not publish private test code, internal test data, or credentials.
