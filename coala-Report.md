# Initial findings

https://travis-ci.org/ariqzuhdi/LintCode/builds/186924483

Status: Red

## File types

Which file extensions did you enable linting, and which bears were used?

| Ext.  | Bears used
| ----- | -----------
| .*    |  FilenameBear, coalaBear, InvalidLinkBear
| .yml  |  LineLengthBear, YAMLLintBear
| .md   |  MarkdownBear, LineLengthBear
| .py   |  PycodestyleBear
| .java |  CheckstyleBear
| .cpp  | ClangComplexityBear, GNUIndentBear, CPPCleanBear, CPPCheckBear
| etc   |

Which file types are not supported? none

Which file types had errors? Every file types as mentioned above

## Errors

## GNUIndentBear

```
[NORMAL] GNUIndentBear:
|    | Indentation can be improved.
|----|    | /app/C++/sort-integers-ii.cpp
|    |++++| /app/C++/sort-integers-ii.cpp
|  41|  41| // Time:  O(nlogn)
|  42|  42| // Space: O(1)
|  43|  43| // Heap sort. (unstable)
|  44|    |-class Solution {
|  45|    |-public:
|    |  44|+class Solution
|    |  45|+{
|    |  46|+  public:
|  46|  47|     /**
|  47|  48|      * @param A an integer array
|  48|  49|      * @return void
[INFO][09:18:02] Applied 'ShowPatchAction' on 'C++/sort-integers-ii.cpp' from 'GNUIndentBear'.
```

## InvalidLinkBear

```
[NORMAL] InvalidLinkBear:
|    | Broken link - unable to connect to https://clbin.com (HTTP Error: 404)
Executing section c++...
```

## LineLengthBear

```
README.md
|   1| #â€¢[LintCode](http://www.lintcode.com/en/problem/)â€¢![Language](https://img.shields.io/badge/language-C++%2011-orange.svg)â€¢[![License](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE.md)â€¢![Progress](https://img.shields.io/badge/progress-289%20%2F%20289-ff69b4.svg)
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (276 > 79)
```

## MarkDownBear

```
[NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/LICENSE.md
|    |++++| /app/LICENSE.md
|   1|   1| The MIT License (MIT)
|   2|   2| 
|   3|    |-Copyright (c) 2016 https://github.com/kamyu104/LintCode
|    |   3|+Copyright (c) 2016 <https://github.com/kamyu104/LintCode>
|   4|   4| 
|   5|   5| Permission is hereby granted, free of charge, to any person obtaining a copy
|   6|   6| of this software and associated documentation files (the "Software"), to deal
[INFO][09:18:36] Applied 'ShowPatchAction' on 'LICENSE.md' from 'MarkdownBear'.
```

## PycodestyleBear

```
Python/building-outline.py
|  13| â€¢â€¢â€¢â€¢defâ€¢ComputeSkylineInInterval(self,â€¢buildings,â€¢left_endpoint,â€¢right_endpoint):
|    | [NORMAL] PycodestyleBear (E501):
|    | E501 line too long (81 > 79 characters)'
```

## CheckstyleBear

```
Java/find-peak-element-ii.java
|   4| classâ€¢Solutionâ€¢{
|    | [NORMAL] CheckstyleBear (OuterTypeFilename):
|    | The name of the outer type and the file do not match.
```