# String Permutation

## Permutation Types

Upon executing this program, you are offered two different methods of performing permutations. Below is a description of what those types are and what exactly they mean/do.

### Option 1

> Permutation with partial or no repetition

The program will only use the characters explicitly provided by the user; no more, no less. This means that if a user wants to find the permutations of the string `house`, the program will find all the permutations of that specific string.

Equation used to find the total number of permutations:

* $n!$
* $n! \div (n-r)!$

For an example output of this, [click here](Option-1-Example.txt).

### Option 2

> Permutation with repetition

The program will take the string provided provided by the user, then for each character, adds x number of that character to the string, where x is the length of the output string. This means that if the user wants to find the permutations of the string `house`, then chooses an output length of 5, the program will turn the string into `hhhhhooooouuuuussssseeeee`, then will begin to perform the permutations.

Equation used to find the total number of permutations:

* $n^r$

For an example output of this, [click here](Option-2-Example.txt)

### Key for the equations in both options

Key:

* n = number of characters in input
* r = number of characters in output

## Notes

* In order to identify/prevent duplicates from being created/output to the screen/file, two things have been done:
  * If the permutation type being used is 'Permutation with partial or no
  repetition' and the input string has duplicate characters, the user will be informed and given the option to:
    1) continue with duplicate outputs
    2) remove duplicates
    3) stop and exit script
  * If the permutation type being used is 'Permutations with repetition' and the input string has duplicate characters, the program will automatically remove those duplicate characters
* When performing 'Permutations with partial or no repetition', the maximum output string length (permutation length) must be less than or equal to the length of the input string. But when performing 'Permutations with repetition', there is no maximum output string length.
