# Guideline for everyone working on this code base 

## Great Guide for Writing Maintainable JS Code:
The following is a good coding guideline for JS and TypeScript.  This guideline is based on the Java code discussed in this book (highly recommended!):

[Clean Code: A Handbook of Agile Software Craftsmanship](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)

* For JavaScript [clean-code-javascript](https://github.com/ryanmcdermott/clean-code-javascript)
* For TypeScript [clean-code-typescript](https://github.com/labs42io/clean-code-typescript)


## Coding Style
* Always use ESLint to detect potential issues, such as:
  * Unnecessary imports
  * Unused functions
* Apply prettier preset via ESLint when saving files
  * Setting file is available [here](https://github.com/idekerlab/search-portal/blob/master/.eslintrc.yml)
* Do not ignore warnings from ESLint/IDE

## Component Design
* Keep components as small as possible
* Create components as composition of smaller components
* Try to use React Hooks and functional coding style

## Manual Testing
* Always check console output
  * Once find warnings or errors, fix those immediately

## Testing
(TBD)

## Tooling