| Character      |  Special  | Literal Use 
| ----------- | ----------- | -----------
| \      | Escape character       | \ or part of [unprintable character](https://wangdoc.com/bash/quotation.html)
| $   | expression expansion        | $
| `   | expression expansion     | `


> \ as Escape character: preserve the literal meaning of the next char.


#### Quoting
Quoting **preserves** the literal meaning of the chars

signal quote ' : every character within preserves the literal meaning

double quote " : **$**, backslash, **`**, **!** keep their special meaning.

The weried behavior seen in the bash turns out related to what the shell I am using, details in
https://stackoverflow.com/questions/64457291/how-does-escape-character-work-in-bash-quote
