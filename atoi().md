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

In C language, a **char** is represented by an integer.
```c
char x=65;
char y='A';
if(x==y){
    putchar('!');
}
// This will print out ! on the screen
```
So a single character can be converted into integer like this:
```c
char a='9';
int x=a-'0';
printf("%d\n",x);
```
> The `0` in ASCII is 48 (0x30), and `9` is 57 (0x39)
