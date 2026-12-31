# Lessons: model review gates and retry limits

Guidance only, never authorization.

## A model review is not an enforced gate
- A model that reviews a patch reads text written by whoever made the patch. That text can try to talk it into a pass.
- Start the review yourself on the exact saved bytes. Do not read a verdict from a file that already exists.
- Bind the verdict to a hash of what was reviewed, and apply only those bytes.
- Even then, let a person confirm before a branch, merge or release is made.
- A program running as the same user can often imitate or bypass such a step. Say so; do not call it enforced.

## Retry limits must survive an interruption
- Separate a bad request (refuse for good) from a passing fault (keep it, retry with a limit, then report).
- Count the attempt before doing the work. Otherwise a stop signal or power cut leaves half-made state that the next
  start may treat as a final failure.
- Test the interruption itself, not only the raised error.
