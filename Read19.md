# Message Queues

## Message Queues
- A Queue server runs independently, and is tasked with routing events and messaging between clients.
  - Any connected client can “publish” a message into the server.
  - Any connected client can “subscribe” to receive messages by type.

### What is a message?
- A message is a package of information, categorized by queue and event
- `queue` - Which general bucket does this message belong
i.e. “Database Events”, “Filesystem Events”, “Network Events”, etc
- `event` - What event has happened
i.e. “delete, add, update, connection lost, error”, etc.
- `payload` - data associated with the event
i.e. “record id, record information, error text”, etc.

### Real Time vs Queued Messaging
- At any point lose connection with the server, any messages broadcast by the server will clearly be missed by the client. These are known as “Real Time” messaging systems.

#### Use Case
- An API server responds to a POST request
  - User’s access rights are confirmed
  - The data is analyzed and normalized
  - The data is sent to the database for saving
  - The database “publishes” a message into the queue
    - Queue: DB
    - Event: CREATE
    - Payload: JSON Object containing the created record
  - The API server sends information back to it’s client as normal
- Elsewhere …
  - A logging application is connected to the queue
    - It has subscribed to the “DB” Queue and is listening for `CREATE` events
    - When the above transaction happens, the logger “hears” the `CREATE` event and logs some details to it’s logging database and updates some summary data.
  - A web based ‘dashboard’ application is running and is connected to the queue
    - It also subscribes to `DB`/`CREATE`
    - When this event happens, it updates a counter in the browser for the operator to see that a new record was created.
  - A monitor application is running and is connected to the queue
    - It also subscribes to DB/CREATE
    - When this event happens, it sends a text to all sales people alerting them that a new customer account was created.
  - … and so on.