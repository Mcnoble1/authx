# authx

A simple service for user authentication.
The API is built with the following technologies.

- Express (Typescript)
- Node.js
- PostgreSQL database
- Redis cache
- [NATS](https://docs.nats.io/nats-concepts/what-is-nats)
- [RabbitMQ](https://www.rabbitmq.com/)

## Features

### Authentication
- User registration and login
- Session management
- Password management and security

## Prerequisites

You need to have the following installed

- Git
- Node.js (>=14.x)
- Yarn
- Redis
- PostgreSQL

## Running Locally

- Clone the repository to your local machine
- Navigate into the project directory and run
  ```bash
  yarn
  ```
  This will install all the npm packages.
- In the root directory of the project create a **.env** file and copy the values from **.env.sample** and set the values of the variables correctly
- To run locally you'll need
  - URI to a PostgreSQL database running locally or somewhere in the cloud
  - Redis server running locally or in the cloud.
- To run locally after setting the environment variables correctly.
  - To run in development mode
  ```bash
  yarn start:dev
  ```

## Running tests

- to run tests run
  ```bash
  yarn setup-tests
  yarn test
  ```

## Contributing to the project.

To contribute to the project follow the contribution guidelines as outlined [here](https://www.notion.so/hisa/Git-Guidelines-a66286154643407d90798b9422ea2c27)

## Documentation

Find documentation of the API endpoints [here](https://documenter.getpostman.com/view/390981/UVsJvRfX#fa2f9b91-07a0-4dda-83f3-30407de0cd17)
