## Representing types

## Representing syntax trees

To represent inferred types, let's put them on the "inferredType" field:

```js
1 + 1
```
represented as 
```json
{
"type": "BinaryExpression",
"inferredType": "number",
"start": 0,
"end": 5,
"left": {
  "type": "Literal",
  "inferredType": "Number",
  "start": 0,
  "end": 1,
  "value": 1,
  "raw": "1"
},
"operator": "+",
"right": {
  "type": "Literal",
  "inferredType": "number",
  "start": 4,
  "end": 5,
  "value": 1,
  "raw": "1"
}
}








