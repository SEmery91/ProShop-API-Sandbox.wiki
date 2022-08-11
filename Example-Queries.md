# Understanding Queries

A simple query to find the Contact ID, Company Name, Type, and Status of ProShop Contacts.

Query:
```
{
  contacts {
    records {
      name
      companyName
      type
      status
    }
  }
}
```

Result:
```
{
  "data": {
    "contacts": {
      "records": [
        {
          "companyName": "Adion Systems Inc",
          "name": "ADI1",
          "status": "Active",
          "type": "Client"
        },
        {
          "companyName": "Example Company",
          "name": "EXA1",
          "status": "Active",
          "type": "vendor"
        }
      ]
    }
```
If you want to know how many records are in the contacts module, you could add "totalRecords" to your query.

Query:
```
{
  contacts {
    records {
      name
      companyName
      type
      status
    }
   totalRecords
  }
}
```

Result:
```
{
  "data": {
    "contacts": {
      "records": [
        {
          "companyName": "Adion Systems Inc",
          "name": "ADI1",
          "status": "Active",
          "type": "Client"
        },
        {
          "companyName": "Example Company",
          "name": "EXA1",
          "status": "Active",
          "type": "vendor"
        }
      ],
     "totalRecords": 2
    }
```
If you have more than 20 contacts, you may notice that they aren't all coming through. This is because nodes in ProShop GraphQL are limited to sets of a fixed size. This drastically improves performance of the query. 

<strong>By default, the set is limited to 20 records</strong>, but we can change this by passing the pageSize argument into our query.

Query:
```
{
  contacts(pageSize: 100) {
    records {
      name
      companyName
      type
      status
    }
   totalRecords
  }
}
```
The query will now return the top 100 records. 

As with "totalRecords", if we want to see how many records we are viewing, we can use the "pageSize" field.
```
{
  contacts(pageSize: 1) {
    pageSize
    records {
      name
      companyName
      type
      status
    }
   totalRecords
  }
}
```
Result:
```
{
  "data": {
    "contacts": {
      "pageSize": 1,
      "records": [
        {
          "companyName": "Adion Systems Inc",
          "name": "ADI1",
          "status": "Active",
          "type": "Client"
        }
      ],
      "totalRecords": 2
    }
  }
}
```

# Contacts Queries
Basic Contact Data
```
{
  contacts{
    pageSize
    records {
      name
      companyName
      type
      status
    }
   totalRecords
  }
}
```
Basic contact data for active clients
```
{
  contacts(filter: {status: ACTIVE}){
    pageSize
    records {
      name
      companyName
      type
      status
      
    }
   totalRecords
  }
}
```
Get active contacts modified after a given time. (Note time is in ISO 8601 format)
```
query getContactInfo {
  contacts(filter: {status:ACTIVE, lastModifiedTime: {greaterThan:"2022-08-04T15:52:40Z"}}) {
    records {
      name
      companyName
      type
      status
      lastModifiedTime
    }
  }
}
```
# Invoices
```
query getBookedInvoices{
  invoices (filter: {status:BOOKED, lastModifiedTime: {greaterThan: "20200804T155240Z"}}, pageSize:9999999){
    records{
      invoiceId
      invoiceDate
      status
      lastModifiedTime
      items(pageSize:999999){
        records{
          accountNumber
          part{
            partName
            partNumber
          }
          perLineTaxRate
          perLineTaxRatePercent
          partDescription
          quantity
          pricePer
          unit
          lineItemType
        }
      }
      customerPO{
        poId
      }
    }
    pageSize
    totalRecords
    }
}
```
# Bills
```
query getBookedBills {
  bills (filter: {status:BOOKED, lastModifiedTime: {greaterThan: "20200804T155240Z"}}, pageSize:9999999){
    pageSize
    records{
      billId
      status
      supplier{
        name
      }
      items(pageSize: 9999999){
        pageSize
        records{
          accountNumber
          poItemNumber
          partDescription
          pricePer
          quantity
          taxType
          unit
          purchaseOrder{
            id
          }
        }
      }
    }
    totalRecords
  }
}
```
# Parts Queries
# COTS Queries
# Customer Purchase Orders
```
query OutstandingPoValue {
  customerPOs(pageSize: 1000, pageStart: 1) {
    pageSize
    pageStart
    records {
      client {name}
      clientPONumber
      createdBy {firstName}
      dateEntered
      isComplete
      partsOrdered(pageSize: 100, pageStart: 1){
        records{
          quantityOrdered
          qtyInvoicedFor
          lineWorkOrder{
            status
          }
        }
      }
      totalAmount
    }
    totalRecords
  }
}
```