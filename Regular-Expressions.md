* Regular expression cheat sheet
## Basic Matching

| Sequence  | Description |
| ------------- | ------------- |
| .  | Anything |
| \d  | 012345678  |
| \D  | Non digit  |
| \w  | letters, digits and _ |
| \W  | Non digits |
| _ | Space |
| \t | tab |
| \r or \n | New line |
| \s | Whitespace |
| \S | Non whitespace |
| \c | Control character |
| \x | Hexadecimal digit |
| \O | Octal digit |

## Character Classes -- [...]
Matches any of the character in the class

| Example  | Description |
| ------------- | ------------- |
| [aeiou]  | Matches vowels |
| [^aeiou]  | Non vowels including non letters  |
| [a-e]  | Matches a,b,c,d,e  |
| [0-9a-e]  | Matches 0123456789abcde |

## Boundaries
Anchoring pattern to edges

| Pattern  | Description |
| ------------- | ------------- |
| ^ | Start of string, or start of line in multiline pattern |
| \A | Start of string |
| $ | End of string, or end of line in multi-line pattern |
| \Z | End of string |
| \b | Word boundary |
| \B | Not word boundary |
| \< | Start of word |
| \> | End of word |

## Quantifiers

| Pattern  | Description |
| ------------- | ------------- |
| X* | 0 or more of repetitions of | |
| X+ | 1 or more repetitions of X |
| X? | 0 or 1 instance of X |
| X{m} | exactly m instances of X |
| X{m,} | at least m instances of X |
| X{m,n} | between m and n  instances of X |

Example C++
-----------
1. https://www.softwaretestinghelp.com/regex-in-cpp/