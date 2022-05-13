This document provides tips and tricks to assist in converting VRML files from cybertown to work with X_ITE.

## REFs may not like names that start with numbers. You may need to change the name or remove it all together.

Example:

```
REF 3Dfx [] {}
```

## PROTOs can only have one child and therefore, must be wraped in a Group.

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

## References to blaxxun.com

Some references to stuff on blaxxun.com and uri: stuff needs to be replaced or deleted for stuff to render.

## Gravity in Moving Viewpoints

In X_ITE, gravity takes effect during moving Viewpoints. Unsure which behaviour is correct, workaround is a NavigationInfo identical to main one except NONE navigation with routing to hook them up.
