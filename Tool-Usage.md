For this testing guidance we have chosen [Cypress](https://www.cypress.io/)
> _Cypress is a next generation front end testing tool built for the modern web. We address the key pain points developers and QA engineers face when testing modern applications._

The choice for Cypress was informed by our [research](Tool-Choice) and by a community [Survey](https://github.com/bcgov/automated-testing/blob/main/survey/Test%20Automation%20Survey.pdf).

Cypress has excellent documentation and most of the tool topics addressed in this guidance are discussed there. We will refer to those locations when needed. The guidance provided here is to help you get started with Cypress as a E2E Test Automation tool as smoothly as possible.

# Installation
To speed up installation and initial configuration of Cypress, an install script was created that allows for:
* Install JavaScript or TypeScript support
* Choose simple or advanced install (simple means no additional libraries installed)
* Install/configure the following libraries (and example code):
  * [cypress-keycloak](https://github.com/babangsund/cypress-keycloak) - To support login through our Keycloak facilities
  * [@faker-js/faker](https://fakerjs.dev/guide/) - Faker is a popular library that generates fake (but reasonable) data and is very useful in creating tests
  * [cypress-file-upload](https://www.npmjs.com/package/cypress-file-upload) - Adds a custom [Cypress](https://cypress.io/) command that allows you to make an abstraction on how exactly you upload files through HTML controls and focus on testing user workflows.
  * [cypress-plugin-api](https://github.com/filiphric/cypress-plugin-api) - Cypress plugin for effective API testing. Imagine Postman, but in Cypress. 
  * typescript - To provide Cypress TypeScript support.


