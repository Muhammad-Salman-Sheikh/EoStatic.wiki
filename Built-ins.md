# Built-ins : 

The language already has 3-4 built-in functions and all of these are performed by different methods and they all exit by throwing an error to `stderr`. The current preloaded function (built-ins) are : 

- `Hello, World!` can be achieved if the first entry in the program is not `;` and the program comprises entirely of 1 token
- `FizzBuzz` program can be achieved if the user runs an empty program. i.e : `''` . This will output the FizzBuzz program with all entries separated by new lines
- `Prime test` this can be achieved if the user enters doesn't start their program with `;` but the length of the program is more than one token. In this case it checks for two additional conditions and they are : 
    - If the user provides an input via `stdin` , it performs the primality test on that number and returns _true/false_ .
    - If no number is provided to `stdin` , it performs the primality test on the first number in the _code_

---