# STRING MANIPULATION

## Creating a string buffer
In the file you wish to use a string in create a variable near the top like so:
```
char stringBuffer[0x100];                    //0x100 should be plenty of size
```

## Updating text in a buffer
When updating text in a buffer you may notice an overlap of the old string that used to be there. To get around this you should clear the buffer like so:

```
_bzero(&stringBuffer sizeof(stringBuffer));
```

## Concatenation:
Strictly speaking concatenation here only appends to the end of a string, but we use concatenation to an empty buffer to ***set*** a string.

**text.c** :: `char* strcat(char* destination, const char string);`

### Usage:
```
_bzero(&stringBuffer, sizeof(stringBuffer)); // clear string buffer
strcat(&stringBuffer, "wow");                // string = "wow"
strcat(&stringBuffer, " thats cool");        // string = "wow thats cool"
```

## Formatting Values
In order to insert values into strings you can use the sprintf like functions:

```
// Set stringBuffer equal to the string
_sprtinf(&stringBuffer, "text %d", value);         // string = "text 40" (for example)

// Append sprintf to the current string (similar to strcat usage)
_sprintfcat(&stringBuffer, "text %d", value);       // Add a space if necessary when appending
```

# PRINTING AND CONVERSION

## Note
It is important to note that for text to appear in the game it must be in EUC-JP format.
Whereas ascii uses a char, we must use u16 buffers for this as the chameleon twist EUC-JP charcater-set is two-byte. We have built a function to do this conversion for you, so use the string manipulation above and then follow below:

## EUC-JP Conversion:
**text.c** :: `void convertAsciiToText(void* buffer, char* source);`

### Usage:
// Given a buffer with text for example: `stringBuffer = "test"`
```
convertAsciiToText(&printBuffer, stringBuffer);                     //printBuffer is now valid for Printing
```
