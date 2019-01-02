![](https://github.com/ProcessMaker/bpm/blob/gh-pages/docs/FEEL.svg)

Processmaker FEEL component uses a specific syntax which is based on the Symphony Expression Language. In this document, you can find all supported syntaxes:

## Comparison Operators

### Equiality

`progress == 100`

### Less than
`progress < 100`

### Greater than

`progress > 50`

### Less than or equal to

`progress <= 75`

### Greater than or equal to

`progress >= 25`

## Strings

### Compare a field to a string:

`color == "lightblue"`

### String match to expression:

`color matches "/light/"`

### Concat two strings:

`firstname ~ " " ~ lastname`

## Numbers

### Arithmetic Operations:

`value < risk * 5 + base`

### Check if a number is in a range

`age in 18..45`

## Boolean

### Boolean Operations:

`approved and signed`

`not approved`

`not (approved or signed)`

## Arrays

### Array of numbers
`[1, 2, 3, 4]`

### Array of strings
`["engineering", "marketing"]`

### Check if a value is contained by an array

`group in ["engineering", "marketing"]`

### Check if an array contains a value

`group in allowed_groups`

### Check if an array does not contains a value

`group not in restricted_groups`

## Objects

### Access to object properties

`order.number`

`order.items`

