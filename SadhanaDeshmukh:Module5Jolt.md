# Jolt          

* It's full form is JSON Language for transform 
* It is a JSON-to-JSON transformation library that allows you to convert JSON data from one format.
* Jolt is a lightweight and powerful library that provides a simple and intuitive way to transform complex JSON data structures. 
* It is open-source and written in Java, but it can be used with other programming languages as well. 
* Jolt uses a JSON specification(spec) to define the transformations that need to be applied to the input data. 
* The specification defines a set of operations, such as "shift", "remove", "default", "sort", etc., that can be used to transform the JSON data. 

**JSON**

* It's full from is JavaScript Object Notation.
* It is a lightweight data interchange format that is easy to read and write for humans and machines. 
* It is often used to transmit data between a server and a web application as an alternative to XML. 
* JSON consists of key-value pairs and arrays that can be nested within each other to create complex data structures. 
* JSON data can be easily parsed and manipulated using programming languages like JavaScript, Python, and Java. 

# Operations in Jolt -

### Shift
* The "shift" operation in Jolt is used to move data from one location in the input JSON to a new location in the output JSON
* The "shift" operation uses a specification that defines the mapping between the input and output data.
* Each rule consists of a "left-hand side" (LHS) and a "right-hand side" (RHS). 
* The LHS specifies the path in the input JSON where the data should be taken from, while the RHS specifies the path in the output JSON where the data should be moved to.

We have an input JSON containing information about Clients:
```
{ 
  "client": { 
    "name": "Sample Client", 
    "birthDate": "02/15/1985", 
    "address": "Sample Client street, 123",
    "country": "United States",
    "number": "8888-8888"
  } 
}
``` 
And we want a new JSON with the following structure:
```
{
  "customer" : {
    "fullName" : "Sample Client",
    "birthDate" : "02/15/1985",
    "address" : {
      "street" : "Sample Client street, 123",
      "country" : "United States"
    },
    "phoneNumber" : "8888-8888",
    "mobileNumber" : "8888-8888"
  }
}
```
Our transformation will be:
```
[
  {
    "operation": "shift",
    "spec": {
      "client": {
        "name": "customer.fullName",
        "birthDate": "customer.birthDate",
        "address": "customer.address.street",
        "country": "customer.address.country",
        "number": ["customer.phoneNumber", "customer.mobileNumber"]
      }
    }
  }
]
```

### Default

It is used to add new fields or objects in JSON if they don't already exist.
If the field declared in the transformation already exists in the input JSON, the transformation will have no effect. 
We have an input JSON containing information about Customer:
```
{
  "customer": {
    "name": "Name Default",
    "ssn": "123.456.789.10"
  }
}
```

However, we need a JSON that in addition to the name and ssn, also contains the customer's date of birth.
```
{
  "customer": {
    "name": "Name Default",
    "ssn": "123.456.789.10",
    "birthDate": "01/01/1970"
  }
}
```
Our transformation will be:
```
[
  {
    "operation": "default",
    "spec": {
      "customer": {
        "birthDate": "01/01/1970"
      }
    }
  }
]
```

### Remove

Used to remove fields or objects from a JSON.
The field to be removed must always be assigned to an empty String, 
otherwise there will be an error in the transformation and it will not occur.

if We have an input JSON containing information about Customer:
```
{
  "customer": {
    "name": "Costumer Default",
    "ssn": "123.456.789.10",
    "birthDate": "01/01/1970"
  }
}
```
However, we need a JSON that only contains the customer's name and ssn:
```
{
  "customer": {
    "name": "Costumer Default",
    "ssn": "123.456.789.10"
  }
}
```
Our transformation will be:
```
[
  {
    "operation": "remove",
    "spec": {
      "customer": {
        "birthDate": ""
      }
    }
  }
]
```