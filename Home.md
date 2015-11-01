**Question:** Demonstrate two ways to create an empty hash

_Answer:_ `{}`, `Hash.new`

**Question:** Build a hash with two symbols as keys that each have different strings as values

_Answer:_ `newhash = { :one => "uno", :two "dos"}`

**Question:** Demonstrate how to pass a key into a hash

_Answer:_ build a hash with {} and call with []. `newhash[:one]`

**Question:** What is returned if you pass a key that doesnt exist into a hash?

_Answer:_ `nil`


**Question:** Are hashes ordered? Does it matter order of Keys and Pairs?

_Answer:_ They are ordered in > ruby-1.9. Two hashes with the exact same key and value pairs will eval the same.


**Question:** if we like to return the keys of a hash, what would be their class?

_Answer:_ Array


**Question:** How do you see if a key is in a hash?

_Answer:_ `newhash.keys.include?("value")`