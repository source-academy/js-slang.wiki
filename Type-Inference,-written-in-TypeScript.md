## Representing types

We need a language to describe types, just like ESTree is a language to describe programs. So we need a meta-type, to distinguish the different types. Let us call these meta-types __kinds__. All types collectively are considered members of `Type`.

* Primitive types: 

```json
{ "kind" : "primitive",
  "name" : "number"
}
```

```json
{ "kind" : "primitive",
  "name" : "integer"
}
```
Type inferencers are allowed and encouraged to infer `integer` types whenever possible.

```json
{ "kind" : "primitive",
  "name" : "bool"
}
```

```json
{ "kind" : "primitive",
  "name" : "undefined"
}
```

* Type variables: 

```json
{ "kind" : "variable",
  "name" : string
 }
```

* Function types: 

```json
{ "kind" : "function",
  "argumentTypes" : Type []
  "resultType" :  Type
}
```

* List types: 

```json
{ "kind" : "list",
  "elementType" : Type
}
```

* Pair types: 

```json
{ "kind" : "pair",
  "headType" : Type,
  "tailType" : Type
}
```

## Representing syntax trees

To represent inferred types, let's put them on the "inferredType" field:

```js
1 + 1
```
represented as 
```json
{
"type": "BinaryExpression",
"inferredType": { "kind" : "primitive", "name" : "number" },
"start": 0,
"end": 5,
"left": {
  "type": "Literal",
  "inferredType": { "kind" : "primitive", "name" : "number" },
  "start": 0,
  "end": 1,
  "value": 1,
  "raw": "1"
},
"operator": "+",
"right": {
  "type": "Literal",
  "inferredType": { "kind" : "primitive", "name" : "number" },
  "start": 4,
  "end": 5,
  "value": 1,
  "raw": "1"
}
}








