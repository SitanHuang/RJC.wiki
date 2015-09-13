$ = global variables

: = local variables

@ = class variables

types:

    int
    
    decimal
    
    string
    
    class

support:

    operator overloading

    static methods

    overriding methods

```
load 'std/' + "std.j"
/this is a comment
class p
    fcn a
      puts 'hahaha'
    end
end
p$a
/overriding methods
fcn p$a
puts 'eee'
/puts is method
end
p$a
```
output:
```
hahaha
eee
```