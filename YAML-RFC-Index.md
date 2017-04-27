YAML language changes will be written up as RFCs.

NOTE: RFCs can start in this page and later get moved out to separate pages.

## RFC-1 -- Remove the 1024 character limit

Tests: ...

When the explicit key indicator '?' is not used, content must be scanned to see
whether it is being used as a map key or not. Keys may by plain or quoted
scalars, or flow collections. YAML 1.2 has a 1024 character scan limit. This is
an ugly limitation and can hopefully be removed. We may need to change a couple
things to make it so.

* Plain keys need to be on one line, therefore can be scanned until a newline
  character to see if a ': ' is found.
* Quoted keys can scan until their end quote. The ': ' should follow the end
  quote on the same line. We may even want to limit quoted keys to one line
  (unless the explicit '?' indicator is used).
* Flow collections are the trickier part. We should just not allow them without
  the explicit indicator. The problem is that this is not currently valid.
  ```
  - ? [1,2]: 3
  ```
  It needs to be:
  ```
  - ? [1,2]
    : 3
  ```
  We can allow the ': ' on the same line if the flow collection key is also on
  a single line.

## RFC-2 -- Limit content allowed after the '---' header

Tests: ...

The only content that should be allowed to follow '---' on the same line should
be:

* Simple one line scalar, plain or quoted
* A tag
* An anchor
* A literal '|' or fold '>' indicator (and their modifiers)
* A line comment

All other content should start on a new line.
