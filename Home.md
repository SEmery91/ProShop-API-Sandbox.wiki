# Welcome

Welcome to the ProShop-and-GraphQL wiki! 

The aim of this wiki and repo is to better understand how the ProShop API works, learn more about GraphQL, and build some useful queries!

I don't have a deep background in computer science/ programming, so take any advice with a grain of salt!

For ProShops documentation on their API, check out the following link:

[ProShop API Developer Documents](https://adionsystems.atlassian.net/wiki/spaces/PADD/overview?homepageId=279609513)

GraphQL Tutorial:
[GraphQL tutorial](https://graphql.org/learn/)

# Enable API for your ProShop Install
From the proshop docs:

***
A new update to the API introducing more restrictive CORS security checks for browser-like environments.

Note that this change does not affect server-to-ProShop communications (so anything that's running outside a browser-like environment is unaffected). However, Electron apps like Altair, for example, are the exception because Electron essentially encapsulates a web browser and behaves like one in certain ways.

Clients will need to add their referring domain (the domain from the url of the page that is making API requests) to the “List of allowed domains able to make API requests. Set to “*” to allow all domains (allowListCORS):” in System Config, Developer Tab, Features.

If Clients are using Altair (our recommended GraphQL client), the domain to add is electron://altair
***
![image](https://user-images.githubusercontent.com/64512625/188855189-1bb41406-cadc-4754-bc1c-408b96000365.png)


![image](https://user-images.githubusercontent.com/64512625/188855511-72f30fa0-2520-42ee-a26a-d565a6195552.png)


# Altair GraphQL Client

> Altair GraphQL Client helps you debug GraphQL queries and implementations - taking care of the hard part so you can focus on actually getting things done.

You can request an API token from the ProShop server using the POST command below. Note that inserting the username and password into the POST command is not best practice and should optimally be embedded in the request itself.

Requesting a API token from ProShop API server:
```
https://YOURCOMPANY.adionsystems.com/api/beginsession?username=USERNAME&password=PASSWORD
```
Note: I'm using the Altair Chrome Extension in the images below.
![image](https://user-images.githubusercontent.com/64512625/187612292-b3ba082c-df21-4dd6-83dc-b589e45e3130.png)

You can then request data from the server using the below POST (where <token> is the token you got from the "beginsession" request:
```
https://YOURCOMPANY.adionsystems.com/api/graphql?token=<token>
```
![image](https://user-images.githubusercontent.com/64512625/187613237-b1133cd9-c396-4fb7-9f33-d78bd3aca06b.png)

## Resources

[Altair Website](https://altair.sirmuel.design/)<br>
[Altair Chrome Extension](https://chrome.google.com/webstore/detail/altair-graphql-client/flnheeellpciglgpaodhkhmapeljopja?hl=en)

## One-click Queries

If you are using Altair, you can quickly add queries from the docs with just a click of the button!
1. Click the "Docs" button to load the docs.
<br>:heavy_exclamation_mark: Note that Docs can take a while to load!
2. Sometimes you need to reload docs, do this by hitting the refresh button next to "Docs".
3. Find the Field that you want to build a query for. Here we are making a query for the "Contacts" field.
4. Hover you mouse next to the field and you will see a "ADD QUERY" button.
5. Click the button and Altair will create a query for you!
<br> 📝 Altair will bring in all possible fields for you so you will usually need to edit it down to just what you want.
6. Sometimes Altair can bring in fields that have issues requiring attention (denoted by squiggly red underline). See the [Common Errors](#Common-Errors) Section for more help.
 
![image](https://user-images.githubusercontent.com/64512625/182988541-e6281459-229b-4fef-aa7f-bf12824a5336.png)

# Common Errors

## apiError
```
{
  "apiError": "Invalid token"
}
```
This error commonly occurs if your token has expired. API tokens provided by your "beginsession" request will timeout after a set amount of time (generally 5 mins). You will need to request a new API token to continue.

## Expected a selection on object field
If you run the following query:
```
{
  contacts {
    records {
      name
      createdBy
    }
  }
}
```
you will get the following error:
```
{
  "errors": [
    "Expected a selection on object field createdBy"
  ]
}
```
[From the docs](https://graphql.org/learn/schema/#scalar-types)

>A GraphQL object type has a name and fields, but at some point those fields have to resolve to some concrete data. That's where the scalar types come in: they represent the leaves of the query.

[Stackoverflow question on this error](https://stackoverflow.com/questions/46111514/field-me-of-type-user-must-have-a-selection-of-subfields)

> GraphQL requires that you construct your queries in a way that only returns concrete data. Each field has to ultimately resolve to one or more scalars (or enums). That means you cannot just request a field that resolves to a type without also indicating which fields of that type you want to get back.<br><br>That's what the error message you received is telling you -- you requested a "createdByUser" type, but you didn't tell GraphQL at least one field to get back from that type.

To fix it, just change your request to include a field such as "id", like this:
```
{
  contacts {
    records {
      name
      createdBy {id}
    }
  }
}
```
or you could get the first and last name of the user like this:
```
{
  contacts {
    records {
      name
      createdBy {
        firstname, 
        lastname
      }
    }
  }
}
```
***
