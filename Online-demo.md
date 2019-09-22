On Heroku master will be published in order to find out what this small demo app does. I still recommend you to look at the code part as well :) More stuff will be added soon. The focus will be on GraphQL.

- [GraphQL endpoint](https://graphql-server-schiphol.herokuapp.com/graphql): introspection is turned on and also the playground for testing purposes. Normally for production builds they should be turned off, set `isProduction` accordingly in `./packages/server/src/server.ts`
- [GraphQL visualisation](https://graphql-server-schiphol.herokuapp.com/voyager): visualisation of the current schema.
- [Frontend](https://graphql-schiphol.herokuapp.com): the frontend application consuming GraphQL