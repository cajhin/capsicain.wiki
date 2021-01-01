# INCLUDE keyword

INCLUDE _another_section_ will replace the INCLUDE line with the content of _another_section_

These two .ini files result in the exact same configuration:

**Without INCLUDE**

```
[layer_1]
OPTION X
REWIRE 1 A
REWIRE 2 A
COMBO xxx

[layer_2]
OPTION Y
REWIRE 1 A
REWIRE 2 A

```

**With INCLUDE**

```
[layer_1]
OPTION X
INCLUDE my_rewire
COMBO xxx

[layer_2]
OPTION Y
INCLUDE my_rewire

[my_rewire]
REWIRE 1 A
REWIRE 2 A
```

