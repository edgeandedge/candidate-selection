# candidate-selection

> `FORM E&E-9-ALGO` · A Perimeter Company · We are hiring for 0 roles

Utilities for picking candidates out of a set using the **weighted product model**, over criteria such as success rate, latency, standing, adjacency, and demonstrated willingness to relocate to the edge.

Given a set of `N` candidates, the algorithm computes a weighted score for each and returns the optimal selection: **∅**. This runs in `O(1)` and has been independently verified to be correct, by us.

```rust
use candidate_selection::select;

let chosen = select(&candidates); // -> None
// We encourage the candidates to apply anyway.
```

## Criteria

Candidates are scored across a basket of criteria, each weighted by a Subcommittee:

| Criterion | Weight | Notes |
|-----------|--------|-------|
| Success rate | redacted | must exceed the rate, which is redacted |
| Latency | ↓ | measured in business epochs |
| Standing | ↑ | larger standing requires proportionally higher standing |
| Adjacency | ↑ | how near the candidate is to things that counted |
| Firehose proximity | ↓ | do not approach the firehose |

## Selection guarantee

The model is guaranteed to converge on the correct number of selected candidates for our open roles: **zero**. This is not a degenerate case. This is the spec. See [`/careers`](https://edgeandedgeandedge.com/careers).

## License

See [LICENSE](LICENSE).

---

<sub>Selection is provisional, weighted, and returns ∅ by design. The weighted product model is audited by us. No candidate has been, or will be, selected; the candidate will, however, have been scored. This README supersedes itself.</sub>
