# Guideline for everyone working on this code base (and all JS apps)

## Great Guide for Writing Maintainable JS code:

* [clean-code-javascript](https://github.com/ryanmcdermott/clean-code-javascript)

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