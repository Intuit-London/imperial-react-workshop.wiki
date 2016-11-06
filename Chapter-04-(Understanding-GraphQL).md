## Start GraphQL Server
1. Clone the project from ``
1. Run the command `./gradlew build && java -jar build/libs/invoice-grapqhl-1.0-SNAPSHOT.jar`
1. Install Chrome browser extension `chromeiql` to execute graphql queries.
1. Set endpoint as `http://localhost:8080/graphql`
1. Execute following queries
```json
{
  users {
    id,
    firstName,
    invoices {
      number,
      creationDate,
      totalAmount,
      totalAmount
    }
  }
}
```
1. Making use of `fragments`
```json
{
  users {
    id,
    firstName,
    invoices {
      ...invoicedetails
    }
  }
}

fragment invoicedetails on Invoice {
  number,
  paymentDate,
  creationDate,
  totalAmount
}
```
1. Mutations
