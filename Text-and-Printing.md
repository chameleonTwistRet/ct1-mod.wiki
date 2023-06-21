# STRING MANIPULATION

## Concatenation:
**text.c** :: `char* strcat(char* dest, const char str);`

### Usage:
```
_bzero(&stringBuffer, sizeof(stringBuffer)); // clear string buffer
strcat(&stringBuffer, "wow");                // string = "wow"
strcat(&stringBuffer, " thats cool");        // string = "wow thats cool"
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
