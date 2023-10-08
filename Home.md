This will simply be the different functions and macros of pluresIO explained

a few style things
- a name in all caps means that the thing is a macro

```C
DESC; // a file descriptor, win32 HANDLE on windows and FILE* on linux
GETSTDOUT; // returns a DESC of stdout
GETSTDIN; // returns a DESC of stdin
SETUP; // turns off input echo and newline buffering
EXIT; // resets the terminal an exits the program
ONWIN32(x); // if win32 then do x, else do nothing

char input(DESC in); // takes a single byte from DESC in and returns it as char
int wtc(char c, DESC out); /* writes a single byte from DESC out
  if CARRIAGE_AFTER_NL is defined (it is by default on windows, not on linux) a carriage return will be written after a newline
  if BSP_IS_127 is defined (it is by default on linux, not on windows) a backspace will be
  returned on c == 127*/
int cwtc(char c, int x, int y, DESC out); // prints a character with wtc at position {x, y} to DESC out
int wts(char *s, DESC out); // prints a null terminated string using wtc in a loop to DESC out
int cwts(char *s, int x, int y, DESC out); // prints a string with wts at position {x, y} to DESC out
int clear(DESC out); // clears DESC out via FillConsoleOutputCharacterA on windows and with the escape code '\033[H\033[J' on linux
int cursorshowstate(int state, DESC out); // either shows or hides the cursor depending on state (0 or 1)
int cpos(int x, int y, DESC out); // moves the cursor to {x, y}
int consz(int *ret, DESC out); // returns the console size stdout should be passed through out
```