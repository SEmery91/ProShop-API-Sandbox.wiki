This query will return the "name" (Unique Id), "companyName" (Company Name), "type" (Type), and "status" (Status) of records in the "Contacts" module.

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
  }
}
```

Returns:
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

Returns:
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
