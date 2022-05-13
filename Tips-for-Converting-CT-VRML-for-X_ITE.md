This document provides tips and tricks to assist in converting VRML files from cybertown to work with X_ITE.

1. REFs may not like names that start with numbers. You may need to change the name or remove it all together.

Example:

```
REF 3Dfx [] {}
```

2. PROTOs can only have one child and therefore, must be wraped in a Group.

Example Before:

```
PROTO somename [
]{
  protostuff
}
```

Example After: 

```
PROTO somename [
] { 
  Group{
    children[
      protostuff
    ]
  }
}
```