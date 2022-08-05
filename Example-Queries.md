# Understanding Queries

This query will return the "name" (Unique Id), "companyName" (Company Name), "type" (Type), and "status" (Status) of records in the "Contacts" module.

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
query BasicContactsInfo {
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
If you have more than 20 contacts, you may notice that they aren't all coming through. This is because nodes in ProShop GraphQL are limited to sets of a fixed size. This drastically improves performance of the query. By default, the set is limited to 20 records, but we can change this using "

# Contacts Queries
# Parts Queries
# COTS Queries