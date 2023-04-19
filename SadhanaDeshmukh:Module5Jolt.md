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

# Advantages of Jolt:

* Easy to Use: Jolt is a simple and easy-to-use library that provides a simple way of transforming and validating data.
* Open Source: Jolt is an open-source library that is freely available to download, use and modify.
* Support for Complex Transformations: Jolt supports complex transformations such as nested objects, arrays, and conditional transformations.
* High Performance: Jolt is highly performant and can handle large amounts of data quickly and efficiently.
* Support for Multiple Formats: Jolt supports multiple input and output formats including JSON, XML, and CSV.
Customizable: Jolt provides a customizable framework that allows developers to create their own transformations and validators.

# Disadvantages of Jolt:

* Limited Language Support: Jolt is primarily designed for Java and does not support other programming languages.
* Steep Learning Curve: Jolt has a steep learning curve, and developers who are not familiar with the library may find it difficult to use.
* Limited Community Support: Although Jolt is an open-source library, it has a relatively small community of developers, which may limit the availability of support and resources.
* Limited Integration Options: Jolt has limited integration options with other tools and platforms, which may limit its usefulness in certain contexts.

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

* It is used to add new fields or objects in JSON if they don't already exist.
* If the field declared in the transformation already exists in the input JSON, the transformation will have no effect. 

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

* Used to remove fields or objects from a JSON.
* The field to be removed must always be assigned to an empty String, 
* otherwise there will be an error in the transformation and it will not occur.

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

### Sort 

* Used to sort fields and objects in a JSON in alphabetical order.
* The ordering of fields and objects cannot be configured, therefore all JSON will be affected. 
* Only the fields and objects' names are ordered and not their values.

We have an input JSON containing information about Employee:
```
{
  "employee": {
    "phone": "9 9999-9999",
    "name": "Employee Sort",
    "birthDate": "01/01/1980",
    "role": "JOLT Analyst"
  }
}
```
We need all fields contained in the input JSON to be ordered in alphabetical order:
```
{
  "employee": {
    "birthDate": "01/01/1980",
    "name": "Employee Sort",
    "phone": "9 9999-9999",
    "role": "JOLT Analyst"
  }
}
```
We just need to define the "spec" object that we always use together with the "operation" field.
```
[
  {
    "operation": "sort"
  }
]
```
In Jolt, we can use the "sort" operation to sort an array of objects based on one or more of their properties.    
Example : Jolt specification that uses the "sort" operation to sort an array of objects based on their "age" property:
```
[  {    "operation": "sort",    "spec": {      "age": "asc"    }  }]
```
* Here, the "sort" operation is applied to an array of objects, and the "age" property is used as the sorting criteria.    
* The "asc" value indicates that the sorting should be done in ascending order.           
* If we want to sort by multiple properties, we can specify an array of properties in the "spec" field, like this:              
```
[  {    "operation": "sort",    "spec": {      "age": "asc",      "name": "desc"    }  }]
```

* In this example, the array of objects will be sorted first by "age" in ascending order, and then by "name" in descending order.
* Note that the "sort" operation modifies the order of the input array. 
* If we want to preserve the original order of the input array, 
* we should use the "shift" operation to copy the sorted array to a new location in the output JSON.

### Cardinality

* In Jolt, "cardinality" refers to the number of elements in an array or the number of keys in an object.
* Used to transform simple fields and objects into lists of objects and lists to simple fields.
* When we transform a list of objects to a simple field or object, only the first element of the list will be considered.
* We can use the "cardinality" function in a Jolt specification to count the number of elements in an array or the number of keys in an object. 
* The "cardinality" function is useful for tasks such as filtering or modifying an array based on its size, or determining the number of keys in an object.

We can write specifications as :
```
[
  {
    "operation": "cardinality",
    "spec": {
      "products": "MANY"
    }
  }
]
```
Or we can also write like this :
```
[
  {
    "operation": "cardinality",
    "spec": {
      "products": "ONE"
    }
  }
]
```
### Modify-default-beta:
Modify-default-beta operation is used to modify the values of the fields in the JSON data. It takes a specification of how the values should be modified and returns the updated output. The specification is defined in the form of a JSON object, where keys represent the fields to be modified and values represent the modification to be applied.

### Modify-overwrite-beta:
Modify-overwrite-beta operation is used to overwrite the values of the fields in the JSON data. It takes a specification of new values and returns the updated output with the new values overwritten. The specification is defined in the form of a JSON object, where keys represent the fields to be overwritten and values represent the new value to be applied.
It allows using predefined functions at 'jolt' to change values and even the type of elements


# Wild cards

### &(And)
* In this example, the "&" symbol is used to create a reference to the entire input JSON object. 
* The reference is then assigned to the "person" key in the output JSON. 
* This allows you to access other parts of the input JSON object in later parts of the Jolt specification.
```
[{    
"operation": "shift",    
"spec": 
{      
"firstName": "name.first",      
"lastName": "name.last",      
"age": "age",      
"&": "person"    
}  
}]
```
* For example, in the "spec" field for the "firstName" and "lastName" keys, 
* the reference "name" is used to access the "first" and "last" properties of the "name" object in the input JSON.
* Using references in Jolt can be very useful for simplifying complex specifications and avoiding repetition. 
* However, it's important to use references carefully and avoid circular references, 
* as they can cause infinite loops and other issues.

![Screenshot (6)](https://user-images.githubusercontent.com/124679059/232496909-ac36910f-3c60-4530-84ea-9cfa8dfe604b.png)
![Screenshot (7)](https://user-images.githubusercontent.com/124679059/232497506-433124ef-d912-44b0-98e6-f637d8e00098.png)
![Screenshot (8)](https://user-images.githubusercontent.com/124679059/232497587-86840e2d-2fb6-4870-a49e-959eac24ec69.png)
![Screenshot (9)](https://user-images.githubusercontent.com/124679059/232497642-33aa939e-c8ee-411f-83d2-bc5f6b681780.png)


### * (asterisk)

* References all fields and objects in a JSON without changing their name
* If we want to change some names we can do it as well
* **Operations**: shift, remove, cardinality, modify-default-beta e modify-overwrite-beta

We have an input JSON containing the customer's data:
```
{
  "name": "Customer Example",
  "email": "cliente-exemplo@email.com",
  "document": "1234567890",
  "birthDate": "10/31/1990",
  "address": "Customer Example Street"
}
``` 
And we need this data in an object named "customer", but we need to change the "document" field to a field named "ssn":
```
{
  "customer": {
    "name": "Customer Example",
    "email": "client-example@email.com",
    "document": "1234567890",
    "birthDate": "10/31/1990",
    "address": "Customer Example Street"
  }
}
```
Our transformation will be:
```
[
  {
    "operation": "shift",
    "spec": {
      "*": "customer.&",
      "document": "customer.ssn"
    }
  }
]
```
* Using the wildcard * next to & means that for each field that * finds, & will keep its name and value. 
* This combined use of wildcards is very useful as it allows us to manipulate a JSON without the need to know and declare its content.
* In Jolt, the "*" symbol is used as a wildcard to match any key or index in an array. 
* This can be useful when you want to apply a Jolt operation to all keys or elements in an object or array.

![Screenshot (4)](https://user-images.githubusercontent.com/124679059/232496752-6ad5a9e7-7bad-4515-8f12-2b35883ca6a9.png)

![Screenshot (14)](https://user-images.githubusercontent.com/124679059/232497213-4d45480f-4f54-4d5e-a9a9-466f703b9943.png)


### @ (asperand)

* In Jolt, the @ symbol is also used as part of the syntax for specifying transformations in JSON data.
* The @ wildcard is used in Jolt transformations to match any value in the input JSON data. 
* It is used in conjunction with other Jolt transformation specifiers to define the structure and output format of the transformed JSON data.

We have a information in JSON:
```
{
  "key": "code",
  "value": "123-ABC"
}
```
And we need to group them into a "product" object, relating the "key" field to the "value" field:
```
{
  "product": {
    "code": "123-ABC"
  }
}
```
 Our transformation will be:
```
[
  {
    "operation": "shift",
    "spec": {
      "value": "product.@(1,key)"
    }
  }
]
```
* In "@ (1, key)" we are taking the value of the "key" field to be used as the name of the field that will receive the value of the "value" field ("@value"). 
* The use of @ in both LHS and RHS involves declaring the level at which we are seeking information and counting levels from level 1 onwards.

![Screenshot (13)](https://user-images.githubusercontent.com/124679059/232497060-f8edfd89-6562-4f1a-8fb1-b6068c27b03d.png)

### $ (dollar)

References the name of a field or object contained in the input JSON 
to be used as the value of a field or object in the output JSON. 

We have a input JSON containing product's data:
```
{
  "product": {
    "name": "Product Example",
    "value": 10,
    "category": "CATEG-1",
    "weight": 25
  }
}
```
And we need a JSON to know what product information is being provided:
```
{
  "product": [
    "name",
    "value",
    "category",
    "weight"
  ]
}
```

Our transformation will be:
```
[
  {
    "operation": "shift",
    "spec": {
      "product": {
        "*": {
          "$": "product[]"
        }
      }
    }
  }
]
``` 
* What we did was select all (*) the fields of the object "product", 
* then take the name ($) of each one of them and assign them to a list named "product". 
* That way we can get the name of each field and not their values.

### # (Hash)
* If used in LHS, it has the function of entering values ​​manually in the output JSON.
* In RHS, on the other hand, it is applicable only to create lists and has the function of grouping certain content of the input JSON within the list to be created.

We can use it like this : 
```
[
  {
    "operation": "shift",
    "spec": {
      "product": {
        "*": "product.&",
        "#CATEGORY": "product.category"
      }
    }
  }
]
```
The value contained after the wildcard # will always be assigned to the field declared in the RHS, which in our case is the "category" field within the "product" object.

### | (pipe)

The pipe wildcard is represented by the symbol '|', and can be used to combine multiple transformations in a single Jolt specification.
Each transformation specified using the pipe wildcard is evaluated in order, from left to right. 
This means that the output of one transformation can be used as the input for the next.
The pipe wildcard is useful when you want to apply multiple transformations to the same data, without having to create multiple intermediate objects.
When using the pipe wildcard, it's important to keep the order of the transformations in mind, as this can affect the final output.

Example:

We have an input JSON containing customer data:
```
{
  "customer": {
    "fullName": "Customer Example",
    "email": "customer-example@email.com"
  }
}
```
And we need a JSON of the following structure:
```
{
  "customer": {
    "name": "Customer Example",
    "email": "customer-example@email.com"
  }
}
```
However, in the input JSON, there is the possibility that the field "fullName" comes with the name "customerName", so we need the transformation to be prepared to recognize the two possibilities:
```
[
  {
    "operation": "shift",
    "spec": {
      "customer": {
        "fullName|customerName": "customer.nome",
        "email": "customer.&"
      }
    }
  }
]
```
# Wildcard uses 
|  Wildcard  | Used side |
|------------|-----------|
|    '*'     |    LHS    |
|    '$'     |    LHS    |
|    '\\|'     |    LHS    |
|    '&'     |    Both   |
|    '#'     |    Both    |
|    '@'     |    Both    |


# Map to List

If we have this input JSON 
```
{
  "fruits": [
    {
      "name": "apple",
      "color": "red"
    },
    {
      "name": "banana",
      "color": "yellow"
    },
    {
      "name": "orange",
      "color": "orange"
    }
  ]
}
```
If we want this input to be converted like this -
```
{
  "fruits": [
    {
      "name": [
        "apple",
        "banana",
        "orange"
      ]
    }
  ]
}
```
Then we will write this spec 
```
[
  {
    "operation": "shift",
    "spec": {
      "fruits": {
        "*": {
          "name": "fruits[#].name"
        }
      }
    }
}]

```

# List to Map

If we have this input JSON
```
{
  "fruits": [
    {
      "name": "apple",
      "color": "red"
    },
    {
      "name": "banana",
      "color": "yellow"
    },
    {
      "name": "orange",
      "color": "orange"
    }
  ]
}
```
And we want to transfer this input as this below output JSON
```
{
  "apple": {
    "name": "apple",
    "color": "red"
  },
  "banana": {
    "name": "banana",
    "color": "yellow"
  },
  "orange": {
    "name": "orange",
    "color": "orange"
  }
}
```
Then we will write this following as transformation spec
```
[
  {
    "operation": "shift",
    "spec": {
      "fruits": {
        "*": {
          "@": "@(0,name)"
        }
      }
    }
}
]

```
# Modify Beta Functions -

### List functions 

* toList - returns args as list
* firstElement - returns first element
* lastElement - returns last element
* elementAt - returns element at # index
* sort - sorts the list and returns
* size - returns the size of list

### Type functions

* toInteger - returns toInteger()
* toLong - returns toLong()
* toDouble - returns toDouble()

### Math functions

* intSum - return sum of int array.
* doubleSum - return sum of double array.
* min - take two arguments and return minimum of them.
* max - take two arguments and return maximum of them.
* avg - return average in double.
* abs - return absolute value.
* sort - sort the array.
* divide - returns double value.

### String functions

* concat - concatenate two strings.
* toUpper - convert string into uppercase.
* toLower - convert string into lowercase.
* join - take two arguments and join the array elements together with a character you provided.
