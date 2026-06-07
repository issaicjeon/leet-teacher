# Trie + Wildcard DFS (Search with `.` matching any character)

## When to Use
- You have a Trie of inserted words and queries that include **positional wildcards** — characters whose identity is unknown at query time
- The query walks the Trie, but at each unknown position you must explore **all viable children**, not a single deterministic next step
- Canonical: `'.'` matches any letter (#211); generalizes to any "branch and try all" character class

## Signal — what to look for
- "Add and search word with `.` wildcards" (#211)
- "Search a dictionary where some characters are unknown / regex-style"
- The data is a set of strings (Trie justified) AND queries can branch at runtime (DFS justified)
- **Property-shape signal sentence:**
  > "The input has the property that **stored words share character-by-character prefix structure, and queries traverse that structure with branching at unknown positions**, therefore the operation **walking a Trie character-by-character with DFS recursion at branch points** is safe/efficient."
- **Common signal mistake:** citing the wildcard as the property. The wildcard is a *query feature* the algorithm must handle — not the property of the input that justifies the data structure. Even without wildcards, the Trie would be justified by shared prefix structure. The wildcard is what makes you need DFS *layered on top of* the Trie walk.

## The Layered Structure
This pattern combines two algorithms:
1. **Trie** — justified by the stored-string structure (shared prefixes)
2. **DFS / Backtracking** — justified by the *query* structure (branching at unknown characters)

Confusing the two layers — citing the wildcard to justify the Trie itself — is the most common conceptual error.

## Template
```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.isEnd = False

class WordDictionary:
    def __init__(self):
        self.root = TrieNode()

    def addWord(self, word: str) -> None:
        node = self.root
        for c in word:
            if c not in node.children:
                node.children[c] = TrieNode()
            node = node.children[c]
        node.isEnd = True

    def search(self, word: str) -> bool:
        return self._dfs(self.root, word, 0)

    def _dfs(self, node, word, i):
        # Base case: walked the whole word — must land on a real word end
        if i == len(word):
            return node.isEnd

        c = word[i]
        if c == '.':
            # Wildcard: try every child; succeed if ANY suffix-match works
            for child in node.children.values():
                if self._dfs(child, word, i + 1):
                    return True
            return False
        else:
            # Concrete letter: must follow the matching child or fail
            if c not in node.children:
                return False
            return self._dfs(node.children[c], word, i + 1)
```

## Two Critical Pitfalls

### 1. Forgetting `isEnd` in the base case
When `i == len(word)`, you must return `node.isEnd`, NOT just `True`. Otherwise:
```
addWord("bad")
search("ba")   # returns True under the wrong base case — BUG
```
"ba" is a prefix of "bad" but not itself an inserted word. The `isEnd` flag is what distinguishes inserted words from arbitrary prefixes.

### 2. Wildcard success condition: "any" not "every"
At a `.` position, the search succeeds if **at least one** child's recursive call on `word[i+1:]` returns True. It does **not** require all children to succeed (that would be "every word starting here matches the suffix" — wrong question).

```python
# CORRECT: any-match short-circuit
for child in node.children.values():
    if self._dfs(child, word, i + 1):
        return True
return False
```

## Complexity
- **`addWord`:** O(k) time, O(k) new nodes worst case
- **`search` exact (no `.`):** O(k)
- **`search` with d wildcards:** O(26^d · k) worst case — each wildcard branches into up to 26 subtrees; remaining characters walk linearly
- **Space:** O(N · k) for the Trie (N words, k average length); recursion stack O(k)

## Why hashing fails for the wildcard query
A common wrong instinct is "hash the query string and look it up." This fails because:
- Hashing requires a **complete, known string**. `.at` has no determined hash.
- To use a hash set you'd have to enumerate every substitution: `aat`, `bat`, `cat`, ..., `zat` — 26 lookups per `.`. For `...`, that's 26³ = 17,576 lookups for one query.
- Even with enumeration, hash-set lookup is O(k) per lookup, so total cost is O(26^d · k) — the same as Trie+DFS, but with a much worse constant and no shared work across substitutions.

The Trie+DFS approach amortizes by **only descending into children that exist**. If "bat", "cat", "dat" exist but "aat", "eat", ..., "zat" don't, the Trie short-circuits at each missing child while hashing has to do 26 full lookups regardless.

## Related Algorithms
- **Trie Insert and Search** — the base data structure
- **DFS / Backtracking** — for the wildcard branching (Subsets #78 connection)
- **Hash Set** — fails for wildcards (no partial-walk capability)
- **Word Search II (#212)** — same layered pattern in 2D: Trie of target words + DFS over the grid

## Canonical Problems
- Design Add and Search Words Data Structure (#211)
- Word Search II (#212) — Trie + DFS over a grid (multi-target variant)
- Implement Magic Dictionary (#676) — at most one character substitution

<!-- FSRS
stability: 1.0
difficulty: 6.5
last_review: 2026-05-07
fsrs_due: 2026-05-10
reps: 0
lapses: 0
state: new
-->
