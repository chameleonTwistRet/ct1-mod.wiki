# STRING MANIPULATION

## Creating a string buffer
In the file you wish to use a string in create a variable near the top like so:
```c
char stringBuffer[0x100];                    //0x100 should be plenty of size
```

*remember to not go over the 0x100 value as it could cause unforseen issues*

## Clearing a buffer for use
When updating text in a buffer you may notice an overlap of the old string that used to be there. To get around this you should clear the buffer like so:

```c
_bzero(&stringBuffer sizeof(stringBuffer));
```

## Assigning a String / Concatenation:
Strictly speaking concatenation here only appends to the end of a string, but we use concatenation to an empty buffer to ***set*** a string.

**text.c** :: `char* strcat(char* destination, const char string);`

### Usage:
```c
_bzero(&stringBuffer, sizeof(stringBuffer)); // clear string buffer
strcat(&stringBuffer, "wow");                // string = "wow"
strcat(&stringBuffer, " thats cool");        // string = "wow thats cool"
```

## Formatting Values
In order to insert values into strings you can use the sprintf like functions:

```c
// Set stringBuffer equal to the string
_sprtinf(&stringBuffer, "text %d", value);         // string = "text 40" (for example)

// Append sprintf to the current string (similar to strcat usage)
_sprintfcat(&stringBuffer, "text %d", value);       // Add a space if necessary when appending
```

<br/>

# PRINTING AND CONVERSION
It is important to note that for text to appear in the game it must be in EUC-JP format.
Whereas ascii uses a char, we must use u16 buffers for this as the chameleon twist EUC-JP charcater-set is two-byte. We have built a function to do this conversion for you, so use the string manipulation above and then follow below:

## EUC-JP Conversion:
**text.c** :: `void convertAsciiToText(void* buffer, char* source);`

### Usage:
// Given a buffer with text for example: `stringBuffer = "test"`
```c
convertAsciiToText(&printBuffer, stringBuffer);                     //printBuffer is now valid for Printing
```

## Printing to screen
The game uses a seperate Text Printing function but we have included custom wrapper functions to aid in quality of life.

`void textPrint(f32 xPos, f32 yPos, f32 scale, void *text, s32 style)`

### Usage:
```c
// Given a buffer containing a valid EUC-JP string
textPrint(13.0f, 30.0f, 0.5f, &printBuffer, 1);
```

| style | description |
| --- | --- |
| 1 | Prints bold using the level name fonts |
| 2 | Prints in a thin font |
| 3 | Same as 2 but has a currently unknown use case |
| 4 | Glitched |
| 5+ | Do not appear