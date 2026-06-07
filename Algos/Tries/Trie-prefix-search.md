# Trie Prefix Search (Walk + Collect Words Below)

## When to Use
- You need to find **all words that start with a given prefix** in a dictionary
- Autocomplete / typeahead suggestions
- "Replace words with their shortest root" (#648) — walk the trie, stop at the first `isEnd` you hit
- Combined with DFS in a grid: "Word Search II" (#212) — many target words searched simultaneously

## Signal — what to look for
- "Find all words starting with X"
- "Suggest top-k words for a typed prefix"
- "Replace each word with its dictionary root if a root exists"
- A set of strings with heavy shared-prefix structure → trie wins over hash set

## Two Phases
1. **Walk to the prefix node** — descend character-by-character along the prefix; if any character is missing, no words match.
2. **Collect words from that node downward** — DFS, accumulating characters, recording paths where `isEnd` is True.

## Template
```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.isEnd = False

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

    def wordsWithPrefix(self, prefix: str):
        node = self.root
        for c in prefix:
            if c not in node.children:
                return []
            node = node.children[c]

        # Collect all words below `node`
        results = []
        def dfs(n, path):
            if n.isEnd:
                results.append(prefix + ''.join(path))
            for ch, child in n.children.items():
                path.append(ch)
                dfs(child, path)
                path.pop()
        dfs(node, [])
        return results
```

## Replace-Words Variant (#648)
Walk each word's characters down the dictionary trie; the **first time you hit `isEnd`**, you've found the shortest root — return that prefix. If you fall off the trie before hitting `isEnd`, keep the original word.

```python
def replaceWords(roots, sentence):
    trie = Trie()
    for r in roots:
        trie.insert(r)

    def shortestRoot(word):
        node = trie.root
        prefix = []
        for c in word:
            if c not in node.children:
                return word            # no root applies
            node = node.children[c]
            prefix.append(c)
            if node.isEnd:
                return ''.join(prefix) # first root hit wins (shortest)
        return word

    return ' '.join(shortestRoot(w) for w in sentence.split())
```

## Word Search II (#212) Combination
Insert all target words into a trie; DFS the grid, **carrying a trie node** alongside the position. At each step, look up the cell's character among the trie node's children; if absent, prune. If `isEnd`, record the word. This searches all target words simultaneously in O(rows · cols · 4^L) where L is the longest word — much better than O(rows · cols · 4^L · |words|) without the trie.

## Complexity
- **Walk to prefix:** O(|prefix|)
- **Collect all matches:** O(total characters across matches)
- **Replace words:** O(total characters in sentence)

## Related Algorithms
- **Trie Insert and Search** — companion file; the basic trie operations
- **DFS / Backtracking** — for the "collect downward" phase
- **Hash Set** — O(1) exact match but no efficient prefix collection

## Canonical Problems
- Replace Words (#648)
- Word Search II (#212)
- Implement Trie II — Prefix and Suffix Search (#1268)
- Search Suggestions System (#1268)
- Longest Word in Dictionary (#720)

<!-- FSRS
stability: 1.0
difficulty: 6.0
last_review: never
fsrs_due: 2026-05-02
reps: 0
lapses: 0
state: new
-->
