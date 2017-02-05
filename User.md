[User Guide](User Guide) | [Data Model](Data Model)
***

A user object encapsulates information about a principal user.

| Field Name | Type | Description 
| --- | --- | ---
| id | bigint | ID of the user object 
| createdById | bigint | ID of the principal who created the user 
| createdDate | long | Timestamp at which the user was created 
| modifiedById | bigint | ID of the principal who last modified the user 
| modifiedDate | long | Timestamp at which the user was last modified 
| userName | string | Username of the principal
| email | string | Email address of the principal 

###### Example: User Entity

```javascript
{
  "id": 1,
  "createdById": null,
  "createdDate": 1420666589299,
  "modifiedById": null,
  "modifiedDate": 1444405163287,
  "userName": "admin",
  "email": "admin@somecompany.com"
}
```