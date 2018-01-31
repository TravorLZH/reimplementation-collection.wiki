## Introduction

**atoi** is a function that converts decimal string into integer. Its prototype is

```c
#include <stdlib.h>

extern int atoi(const char* nptr);
```

`str` is the string to be converted

```c
int n=atoi("-24");
printf("%d",n);    // -24
```

## Implementation

> Before reading it, make sure you know the difference between constant pointer and non-constant pointer

In C language, a **char** is represented by an integer.
```c
char x=65;
char y='A';
if(x==y){
    putchar('!');
}
// This will print out `!' on the screen.
```
So a single character can be converted into integer like this:
```c
char a='9';
int x=a-'0';
printf("%d\n",x);
```
> The `0` in ASCII is 48 (0x30), and `9` is 57 (0x39)

So now we can start to implement it!

```c
// Don't forget the prototype!
extern int atoi(const char* str);
```

At first, we defined some necessary variables in this program.

```c
char* x=(char*)nptr;
int res=0;	// stores the final result.
int sign=1;	// stores the sign of the integer,
		// and default is positive.
```

Then we detect whether the string represents a positive or negative integer.

```c
if(x[0]=='-'){		// If it's negative, make the
	sign=-1;	// final result to be negative.
	x++;		// Skip the sign character.
}else if(x[0]=='+'){	// If it's positive,
	x++;		// just skip the sign character.
}
// If no sign at all, treat it as a positive number
// ...
```

Now we can start the conversion. We will be converting every character into string.
```c
char* s=x+strlen(x);		// Get the last address of the string
while(x<s){			// If we haven't met the end of string, enter the loop
	res=res*10+*x-'0';	// Times the final result by ten and add the
				// converted new number to it.
	x++;			// Jump to the next character.
}
```

Don't forget to time the sign to the final integer, otherwise you got a zero positive integer

```c
return sign*res;
```

If you want to copy the implementation. Copy the full source [here](https://github.com/TravorLZH/reimplementation-collection/blob/master/myatoi.c)

