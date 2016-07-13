##Welcome to the sigil-helper wiki!

##code snippets

##initial string-to-letters-used

import string

sentence_str = ("No punctuation should be attached to a word in your list, 
                e.g., end.  Not a correct word, but end is.")

bad_chars = set(string.punctuation + string.whitespace)
unique_letters = set(sentence_str.lower()) - bad_chars

## - http://stackoverflow.com/a/15191876