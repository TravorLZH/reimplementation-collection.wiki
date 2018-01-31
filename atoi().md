## Introduction

**atoi** is a function that converts decimal string into integer. Its prototype is

```c
#include <stdlib.h>

extern int atoi(const char* str);
```

`str` is the string to be converted

```c
int n=atoi("-24");
printf("%d",n);    // -24
```

## Implementation