# Tries (prefix trees) — search by prefix

A **trie** stores strings as a tree of characters, so every shared **prefix** is stored once. It turns "which words start with `car`?" from an O(N·L) scan into an **O(L)** walk (L = word length, independent of how many words you store). Advanced tier of **[[Algorithms]]**.

## Structure

Each node holds `char → child` and a flag "a word ends here."
```ruby
class Trie
  def initialize
    @root = {}                       # nested hashes; :end marks a complete word
  end

  def insert(word)
    node = @root
    word.each_char { |char| node = (node[char] ||= {}) }
    node[:end] = true
  end

  def walk(prefix)                   # the node at the end of prefix, or nil
    prefix.each_char.reduce(@root) { |node, char| node && node[char] }
  end

  def word?(word) = !!walk(word)&.dig(:end)
  def starts_with?(prefix) = !walk(prefix).nil?
end
```

## Why not just a hash set?

A **[[Hashing-and-Hash-Maps|hash set]]** gives O(1) *exact* lookup but knows nothing about **prefixes** — "all words starting with `car`" would need a full scan. The trie is the right tool the moment **prefixes** matter: autocomplete, spell-check, "add-and-search word" with wildcards, IP routing.

## Cost

- **Insert / lookup:** **O(L)** — the length of the word, *not* the number of words.
- **Space:** one node per distinct prefix character — shared prefixes cost nothing extra, which is the whole point.

## The tell

"**Prefix**," "**starts-with**," "**autocomplete / dictionary / word search**," "**add and search word**" → trie. *(For a fixed small alphabet, back the children with a 26-slot array instead of a hash.)*

## Practice — spot the pattern

Roughly easy → hard:

- **Implement Trie** — insert, search, and startsWith.
- **Longest Common Prefix** — shared prefix across a list of strings.
- **Add and Search Word** — search supporting `.` wildcards.
- **Word Search II** — find all dictionary words on a grid. *(trie + backtracking)*
- **Autocomplete** — top suggestions for a typed prefix.

---
**map:** [[Algorithms]] · **→** [[Dijkstra-and-Weighted-Shortest-Paths]]
