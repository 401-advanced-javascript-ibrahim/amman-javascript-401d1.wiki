# Express
---
## Express: Router Parameters
Request ,response, middleware
## Sub Documents in Mongoose:
Mongoose is a schema driven ORM, which gives us the opportunity to provide structure to our Mongo documents. By default, Mongo (all NoSQL Databases, really) are not structured by default
With the addition of “Sub Documents”, Mongoose gives you the ability to take that a step further and use a schema to describe a deeper part of a data model. This can be useful when a document contains potentially a list of other documents

##  Sub-documents docs
Sub Documents are great for supportive data such as comments on a blog post, but they’re not “populated” unless you do this manually. This can be difficult to manage, and does represent a downside to NoSQL modeling

## Joining Data/Documents in Mongo
- populate() is a method we can use in Mongoose to connect 2 collections
  - populate() is a method we can use in Mongoose to connect 2 collections
  - Method 2: Virtual Population
    - Create a virtual field in a document pointed to a field in another one.
    - In pre('find') you do a collection “on the fly” which can be more efficient than storing the relation.


- Pre and Post hooks (middleware)
  - Mongoose allows you to inject logic at various points in the lifecycle of a data record.
  - User can perform validation, normalization


