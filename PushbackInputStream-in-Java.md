Using this we can read the byte ahead (one character ahead) for any use, and push it back to the stream after use.

Use case.
<br>
== --> eq
<br>
= --> <=

In this case, to parse and interpret "==" to "eq", when reading the first "=", need to check what is next character in the stream. After checking and replaced, the already read second "=" character to be pushed to stream back.


