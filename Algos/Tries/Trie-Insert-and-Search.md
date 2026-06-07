# Trie (Prefix Tree) — Insert and Search

## When to Use
- You need to store a **set of strings** with efficient **prefix-based queries**
- Many words share common prefixes — a trie compresses them and avoids redundant comparison
- You need to support both **exact-match search** and **starts-with search** in O(k) time per query (k = key length)
- A hash set would give O(k) exact match but **no efficient prefix queries**

## Signal — what to look for
- "Implement a dictionary supporting `insert(word)`, `search(word)`, `startsWith(prefix)`"
- "Find all words with prefix X"
- "Autocomplete / typeahead"
- "Word search in a grid" (#212) — trie + DFS for many target words at once
- "Replace words with shortest root" (#648)
- "Add and search word with wildcards" (#211)

## Structure
A trie is a tree where each node has up to `|alphabet|` children (typically 26 for lowercase English). Each edge is labeled with a character. A path from root to a node spells a prefix; nodes flagged `isEnd` mark complete inserted words.

```
           root
          /  |  \
         a   b   c
        /    |    \
       p     a     a
      /      |      \
     p      t        t
    /     [end]   [end]
  l
 [end]    "apple", "bat", "cat"
```

## Template
```python
class TrieNode:
    def __init__(self):
        self.children = {}    # char -> TrieNode
        self.isEnd = False    # marks a complete word

class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word: str) -> None:
        node = self.root
        for c in word:
            if c not in node.children:
                node.children[c] = TrieNode()
            node = node.children[c]
        node.isEnd = True

    def search(self, word: str) -> bool:
        node = self._walk(word)
        return node is not None and node.isEnd

    def startsWith(self, prefix: str) -> bool:
        return self._walk(prefix) is not None

    def _walk(self, s):
        node = self.root
        for c in s:
            if c not in node.children:
                return None
            node = node.children[c]
        return node
```

## The Critical Distinction — `search` vs `startsWith`
Both walk down the trie. The **only** difference:
- `search` requires the final node's `isEnd` flag to be True
- `startsWith` requires merely that the walk completed without falling off

Forgetting `isEnd` in `search` is the most common bug: returning True for a string that's a *prefix* of an inserted word but not itself inserted.

## Complexity
- **Insert:** O(k) where k = length of word
- **Search / startsWith:** O(k)
- **Space:** O(total characters across all inserted words) in the worst case (no shared prefixes); much less when prefixes are shared

## Variants
- **Wildcard search (#211):** support `.` matching any single character via DFS at each `.` node, exploring all children
- **Word Search II (#212):** insert all target words into a trie, then DFS the grid carrying a trie node — prune when no matching child exists
- **Compressed/Radix Trie:** collapse single-child chains for memory efficiency

## Related Algorithms
- **Hash Set / Hash Map** — O(k) exact match but no prefix queries
- **Suffix Trie / Suffix Array** — for substring queries (not just prefix)
- **Aho-Corasick** — multi-pattern string matching, trie + failure links
- **DFS / Backtracking** — natural fit for trie-based search variants (wildcards, grid search)

## Canonical Problems
- Implement Trie (Prefix Tree) (#208)
- Add and Search Word - Data structure design (#211)
- Word Search II (#212)
- Replace Words (#648)
- Longest Word in Dictionary (#720)

<!-- FSRS
stability: 1.0
difficulty: 6.0
last_review: 2026-05-07
fsrs_due: 2026-05-10
reps: 0
lapses: 0
state: new
-->
