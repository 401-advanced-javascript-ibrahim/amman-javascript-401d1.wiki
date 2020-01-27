# Express

## Express Routing
- `app.get('/data',(req,res)=?{})` , or can use `app.get('/data',someFunction)` that function takes `req` & `res`

- req: is a big object contains the information that enters the function, like parameters `req.paramas.id` or `req.query.thing`

- res is the data that you send to the browser.

## Express Middleware
- series of functions that reqs goes through, there are two types of middlware: App & Routes.

## CRUD Operations with REST and Express
CREATE => POST

READ => GET

UPDATE => PUT

DESTROY => DELETE

## Server Testing
- Avoid the actual code for testing, but you can export your server as a module in a library, then you can use `supertests`

## Test Pyramid
- Server Testing crosses boundaries
  - Units: Server Internal Functions
    - Mock any integrations (like data fetching)
  - Integration: How it connects to other services
    - Really connect to other services (hard dependencies) 
  - Acceptance
    - The server might be a dependency of some other test








