# Decision criteria

How a run ranks candidate ideas: the new ideas it comes up with, the Open
list in [pool/candidates.md](../pool/candidates.md), and the alternatives
section of each pitch. Edit this file to change how your own runs rank
ideas; the run reads it every time.

Rules:
- The criteria apply in order. A later criterion only breaks ties, or
  near-ties, on the earlier ones.
- Each criterion gives its name, the question it asks, and what counts in
  an idea's favour.
- A novelty note marked "from memory" counts as weaker evidence than one a
  survey checked.

## Criteria

1. **Novelty:** does any Lisp library already attempt this? An idea with no
   known Lisp implementation ranks above one with partial prior art, and
   one with full prior art isn't pitched at all.
2. **Gap filled:** how much would Common Lisp programmers miss it? An idea
   that other languages treat as standard infrastructure, with no portable
   Common Lisp counterpart, ranks above a niche convenience.
3. **Usefulness:** how many Common Lisp programmers would use it in their
   own libraries and software, and how often? Broad, reusable building
   blocks rank above tools for a single application.
4. **Fit with existing libraries:** would it stand better as a library of
   its own than as a feature of an existing one? An idea that would fit
   better inside another library, yours or someone else's, ranks lower.
