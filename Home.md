**Question:** Demonstrate two ways to create an empty hash

_Answer:_ `{}`, `Hash.new`

**Question:** Build a hash with two symbols as keys that each have different strings as values

_Answer:_ `newhash = { :one => "uno", :two "dos"}`

**Question:** Demonstrate how to pass a key into a hash

_Answer:_ build a hash with {} and call with []. `newhash[:one]`

**Question:** What is returned if you pass a key that doesn't exist into a hash?

_Answer:_ `nil`

**Question:**  How would you merge one hash into another hash?

_Answer:_ `newhash.merge!({:newvalue => 7, :another => 8})`

**Question:**  How would you add a key value pair to an existing hash?

_Answer:_ `newhash[:key] = value`

**Question:**  Are these both strings `"one"` and `'one'`?

_Answer:_ Yes

**Question:**  Make a string with quotes inside the string.

_Answer:_ `"He said \"hi\" to me" .. the \ escapes the "`

**Question:**  Why would you use double or single quotes?

_Answer:_ Example 'He said "hi" to me' and "I don't do that" ...double quotes to get single quote.. single to get double within

**Question:** Are hashes ordered? Does it matter order of Keys and Pairs?

_Answer:_ They are ordered in > ruby-1.9. Two hashes with the exact same key and value pairs will eval the same.

**Question:** if we like to return the keys of a hash, what would be their class?

_Answer:_ Array

**Question:** How do you see if a key is in a hash?

_Answer:_ `newhash.keys.include?("value")`

**Question:**  What is a here document? describe and create one in ruby

_Answer:_ It is a string literal that preserves whitespace line breaks and such.
‌‌‌‌‌‌‌`<<delimiter (on its own line)
..
..
delimiter‌‌`
you have to say ‌‌‌`newstring = <<delimiter
....
delimiter`

**Question:** What is the shovel operator and what does it do for strings?

_Answer:_ ‌`<<` it will concatenate .. same as `+=` `string1 << string2`

**Question:** What is the difference between += and << ?

_Answer:_ ‌`+=` re-assigns to the variable. `<<` will modify that variable.


**Question:** What is the output? "\n".size What is "\t"?

_Answer:_ ‌`1`, \t "slash t" is tabbed space


**Question:** How do you interpolate into a string?

_Answer:_ ‌Use double quotes and #{ } within it. `"xxxx #{var}"`

**Question:** How would you split this string? "One two three" what do you get back when split?

_Answer:_ ‌`newstringarray = string1.split`, it returns an array split with no args will split on blank spaces