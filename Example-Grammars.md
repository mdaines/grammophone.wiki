### Arithmetic Expressions

```
A -> a B .
A -> a .
B -> A | b .
```
[Analyze](https://mdaines.github.io/grammophone/?s=ZXhwIC0+IGV4cCAiKyIgdGVybSB8IHRlcm0gLgp0ZXJtIC0+IHRlcm0gIioiIGZhY3RvciB8IGZhY3RvciAuCmZhY3RvciAtPiAiKCIgZXhwICIpIiB8IG51bWJlciAuCg==)

### Dangling Else

```
statement -> if_stmt | other .
if_stmt -> if "(" cond ")" statement |
  if "(" cond ")" statement else statement .
cond -> true | false .
```
[Analyze](https://mdaines.github.io/grammophone/?s=c3RhdGVtZW50IC0+IGlmX3N0bXQgfCBvdGhlciAuCmlmX3N0bXQgLT4gaWYgIigiIGNvbmQgIikiIHN0YXRlbWVudCB8CiAgaWYgIigiIGNvbmQgIikiIHN0YXRlbWVudCBlbHNlIHN0YXRlbWVudCAuCmNvbmQgLT4gdHJ1ZSB8IGZhbHNlIC4K)