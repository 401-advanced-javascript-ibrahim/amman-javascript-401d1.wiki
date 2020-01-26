# HTTP and REST

## HTTP:
- Stands for hyper text transfer protocol
- it is a stateless req-res application layer protocol.
- it is the foundation of the WWW.

## HTTP Requests:
- the request is formatted in in text transferred using TCP
- the first line of the request contains the `METHOD`,`URL`,and `HTTP VERSION`.
- it used the colon to separate the headers.
- the semicolon used to separates the values of the header.

## HTTP Response:
- the response is formatted in the text transferred using TCP.
- the first line of the request contains the `HTTP VERSION`,`STATUS CODE`,and `STATUS MESSAGE`.
- its formatted the same way as the request.

## REST:
- is acronym for REpresentational State Transfer.
- it uses a common set of methods (verbs) to operate on the state of a resource (noun)
 
- **RESTful Endpoint:**
  - is a URL that identifies the resource. 
  - `http:// - Protocol/Scheme`
  - `api.server.com - Domain or Server`
  - `/api/v1 - API Endpoint`
  - `/people - The resource (This identifies a collection: all people)`
  - `/people/12345 - A more specific resource: The person with id 12345`

## REST Documentation (Swagger):
- The standard for documenting REST APIs is with a “live” documentation system: Open API (formerly “Swagger”)

### Generating your own Swagger Documentation:
- Visit and review the docs and overview at [Swagger.io](https://swagger.io/)
- Sign in to the [Swagger Inspector](https://inspector.swagger.io/builder)
- Visit your API, using all applicable REST endpoints and data
- Note that on the right side, it’ll keep your history
- Once you’ve gone through all of your routes, use the radio buttons select the routes you want to document
- Click the “Create API Definition” button
- Follow the instructions to import your new API documentation to Swagger Hub
- You can leave it running there, or download the definition as .yml or .json and use it in your own project




