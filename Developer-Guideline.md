# Guideline for everyone working on this code base 

## Great Guide for Writing Maintainable JS Code:
The following is a good coding guideline for JS and TypeScript.  This guideline is based on the Java code discussed in this book (highly recommended!):

[Clean Code: A Handbook of Agile Software Craftsmanship](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)

* For JavaScript [clean-code-javascript](https://github.com/ryanmcdermott/clean-code-javascript)
* For TypeScript [clean-code-typescript](https://github.com/labs42io/clean-code-typescript)

## Coding Style
* Try *NOT* to invent your own style
  * There are curated best practices as a preset in modern tools
  * In our case, it is Prettier's standard preset
* Always use ESLint to detect potential issues, such as:
  * Unnecessary imports
  * Unused functions
  * Violation in naming
* Apply prettier preset via ESLint when saving files
  * Setting file is available [here](https://github.com/idekerlab/search-portal/blob/master/.eslintrc.yml)
* Do not ignore warnings from ESLint/IDE

## Component Design
* If you need to add a new UI component, create a new file and start from there
  * Do not add large/complex new component to an existing one
* Keep components as small as possible
* Create components as composition of smaller components
* Try to use React Hooks and functional coding style

## Manual Testing
* Always check console output
  * Once find warnings or errors, fix those immediately

## Testing
* The basic testing framework for this project is [Jest](https://jestjs.io/en/)
  * Read their documents to write basic Unit tests
* Keep tests in ```__test__``` folder
* https://create-react-app.dev/docs/running-tests

### Unit Testing
* Models (reducers), actions, API clients and utility modules should have unit tests.  Since it does not have view, it is relatively easy to add some important ones


### Components
*  

## Tooling
* You can choose any IDE/editor, but must use the following
  * [ESLint](https://eslint.org/)
  * [Prettier](https://prettier.io/)
  * [yarn](https://yarnpkg.com/lang/en/)
  * TypeScript is partially introduced to this app.  Since it is a superset of ES6+, we can update the code base gradually.