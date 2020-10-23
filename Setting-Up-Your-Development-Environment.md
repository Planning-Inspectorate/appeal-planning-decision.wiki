# Pre-requisites

* Install [NVM](https://github.com/nvm-sh/nvm/blob/master/README.md)
* Using NVM, install Node.JS v14.14.0

# Using VSCode for Development
* Install the following extensions:

  * ESLint
  * Prettier
  * Nunjucks for VSCode (optional but provides Nujucks template formatting)

* Enable the "Format On Save" option in VSCode Settings.
* Choose "Prettier" as the Code Formatter.

# Using JetBrains (WebStorm/IntelliJ) for Development

1. Recognise that you're cooler than the VSCode people
2. ESlint/Prettier support is installed by default. These should prompt you to ask if you want to auto-format. If they don't, go to "Settings" and...
    * Prettier - search for "prettier", set "run for files" to `{**/*,*}.{js,ts,jsx,tsx}` and click "on code reformat" and "on save"
    * ESLint - search for "eslint" and set "automatic ESLint configuration"
