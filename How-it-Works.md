# How it Works

GraphQL acts as a universal query interface that will fetch and mutate data against datasources (ex. APIs, databases, other GraphQL instances). This sample application uses the Apollo GraphQL server.

## MySQL Example

This example is configured for a MySQL database. Some mapping/"wiring" is needed so the GraphQL server knows what endpoints to expose, what schemas exist, and how to fetch the data (ex. SQL Query). 

### schema.js
GraphQL schemas are contained in sceham.js. This is the first stop to see what can be queried against GraphQL.

### resolvers
Resolvers are another concept in GraphQL. They return data, given arguments from the GraphQL query. In `src/resolvers.js` there's a `Query` key that maps directly to the GraphQL query, and there's also an `Album` key that is used for pulling associated data (ex. many to many relationship).

Apollo use [default resolvers](https://www.apollographql.com/docs/apollo-server/data/resolvers/#default-resolvers) if none are given. These don't work for this MySQL scenario.

### ORM
The Apollo server doesn't have any magical SQL generator, so that wiring needs to be created for it. The initial config for the ORM can be found in `src/utils.js`, starting at `module.exports.createStore` (invoked in `src/index.js`). This app uses [Sequelize](https://sequelize.org/), a node ORM.

### apollo-datasource
Apollo uses [datasource](https://www.apollographql.com/docs/apollo-server/data/data-sources/) classes to wrap data-fetching logic, it also gives a simplified interface for interacting with data types. In this app, the Sequelize ORM calls are encapsulated in the datasource methods.

