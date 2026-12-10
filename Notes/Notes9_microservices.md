# Microservices + Socket

## What is microservice ?

Instead of one big backend that does everything, you split it into several small backends. Each one owns one business job (e.g. accounts, payments, notifications), runs on its own, and can be deployed and scaled independently. They talk to each other over the network. To have true microservices each microservice MUST have separate DB

This gives:

- independent deployment
- independent scaling
- independent development
- independent crashes/failures
- cleaner boundaries

Two separate systems (B-Ends: bank-api and chat-service) communicate using RabbitMQ.

use Nest.js as a Back-end

in case of chat -> should be open connection, therefore need to install Socket.IO, if it is just usual microservice, use usual Nest.js + separate DB

```JS
nest new chat --skip-git  //isnatll Nest.js

cd chat

//for Production is better to use Socket.IO on top of Nest WebSockets, rather than raw WebSocket initially
//Socket.IO or ws is the underlying transport/library
//Nest supports Socket.IO through its WebSocket gateway system, and Socket.IO also gives you useful features around rooms, reconnection, acknowledgements, etc.
npm install @nestjs/websockets @nestjs/platform-socket.io socket.io   //Install Socket.IO

//Install Prisma:
npm install @prisma/client
npm install -D prisma

//Initialize Prisma
npx prisma init
```

```JS
 npm i @nestjs/common @nestjs/config @nestjs/core @nestjs/jwt @nestjs/mapped-types @nestjs/microservices @nestjs/platform-express @nestjs/platform-socket.io
  @nestjs/typeorm @nestjs/websockets amqp-connection-manager amqplib

//amqp-connection-manager amqplib <-RabbitMQ

// @nestjs/microservices - is an official NestJS package that gives you a transport-agnostic messaging layer, so your services can talk to each other without you writing raw RabbitMQ/Kafka/TCP client code yourself.

// What problem it solves (@nestjs/microservices)
// Without it, you would use amqplib, kafkajs, ioredis, etc. directly, manage connections, serialize messages, route them to handlers, handle acknowledgements, and so on. The package wraps all of that in the NestJS style you already know: decorators, DI, modules, guards, pipes, interceptors.
```

### ⭐ Different communications between servers:

- TCP / Redis: simple and fast, but no safety net. Good for learning, or for data you can afford to lose.
- RabbitMQ: a “post office”. It holds messages in queues, retries, acknowledges, dead-letters. Best for “this must be processed eventually” (send email, process payment event).
- Kafka: a “durable event log”. Millions of events/sec, multiple consumers can re-read history. Best for audit trails, analytics, event sourcing. Overkill for most apps.
- gRPC: like calling a function in another service with a strict contract (.proto). Best when service A needs an answer from service B right now.

# Socket.IO

![pic13](https://github.com/Julian22222/PRACTICE/blob/main/Notes/IMG/client_B-endcommunication.jpg)

# 👀 Socket.IO Vs. WebSocket connection

- It is Direct frontend-to-microservice communication
- Socket.IO/ WebSocket - it is real-time communication between a client and a server(bankapp and bank-api).
- The Gateway is related to Socket.IO/WebSocket. You can create gateway file in the bank-api (Single entry point ) or chat-service (Direct microservice connection) depending of your architecture.
- If you want bank-api to be the single entry point for the frontend, you put the Socket.IO Gateway in bank-api instead of chat-service. Depending where you put gateway file - if in bank-api (B-end ) and then all the microservices will communicate through that B-end (bank-api) -> and it will be a single entry point. If microservice has a gateway file then it uses direct connection.
- bankapp/src/lib/chat-socket.ts ???and hooks/useChat ??

```JS
//✅ why choose Socket.IO in Production over WebSocket
//Socket.IO normally establishes a WebSocket connection, but provides additional reliability features such as fallback to HTTP long-polling and automatic reconnection.

//Advantages of Socket.IO:
//The biggest advantage: reconnection (if you loose theconnection or signal, with raw WebSocket you have to write it manually)
//Rooms are extremely useful for chat -> Conversation A room ,Conversation B room ...
//Scaling becomes much easier
//Socket.IO gives you an event-oriented API
//Acknowledgements are useful for messaging
//Socket.IO provides more functionality, but that comes with overhead.


Next.js → Socket.IO client → Socket.IO → NestJS Gateway → Chat service → DB/Redis

//rather than:
Next.js → native WebSocket → NestJS WsAdapter → Chat service



//Why I'd choose Socket.IO for your chat

| Concern                      | Raw WebSocket   | Socket.IO          |
| ---------------------------- | --------------  | ------------------ |
| Basic realtime messages      | ✅              | ✅                 |
| Automatic reconnect          | ❌ build it     | ✅                 |
| Connection state handling    | ❌ build it     | ✅                 |
| Rooms                        | ❌ build it     | ✅                 |
| Namespaces                   | ❌              | ✅                 |
| Broadcast to groups          | ❌ build it     | ✅                 |
| Acknowledgements             | ❌ build it     | ✅                 |
| Fallback when WS unavailable | ❌              | ✅                 |
| Multi-server adapter         | Build yourself  | Redis adapter etc. |
| Protocol overhead            | 🟢 Lower        | 🟡 Higher          |
| Maximum control              | 🟢              | 🟡                 |
| Development complexity       | 🔴 Higher       | 🟢 Lower           |


```

# Architecture

```JS
                          ┌─────────────────────┐
                          │     Next.js F-End   │
                          │                     │
                          │  REST + Socket.IO   │
                          └──────────┬──────────┘
                                     │
                  ┌──────────────────┴──────────────────┐
                  │                                     │
              HTTP/REST                        WebSocket/Socket.IO
                  │                                     │
                  ▼                                     ▼
        ┌──────────────────┐                 ┌──────────────────┐
        │ Nest.js B-End    │                 │   Chat Service   │
        │    bank-api      │                 │    Nest.js       │
        │                  │    RabbitMQ     │                  │
        │ Users/Auth/etc.  │◄───────────────►│ WebSocket Gateway│
        └────────┬─────────┘                 │ Chat business    │
                 │                           │ logic            │
                 ▼                           └────────┬─────────┘
          Existing DB                                 │
                                                      ▼
                                              ┌─────────────────┐
                                              │ PostgreSQL      │
                                              │ Chat DB         │
                                              └─────────────────┘
----------------------------
- bank-api manages banking-related functionality and user authentication.
- chat-service manages chat-related functionality and chat data.


//bank-api - main Nest.js API
Responsible for:
-JWT Authentication
-Users
-Profiles
-Business logic
-Permissions
-Payments
-Orders/etc.


//Chat Nest.js service/ ✔ Microservice
Responsible for:
-WebSocket/Socket.IO connections
-Conversations
-Participants
-Messages
-Read status
-Typing status
-Online/offline status
-Message delivery
-Chat-specific authorization
-saving messages
-retrieving chat history
-marking messages as read
-validating messages
-any chat business logic

```

```JS
//IF you use JWT in main Nest.js gives you JWT access token

// Then when connecting to chat:
Next.js
   │
   │ WebSocket connection
   │ Authorization: JWT
   ▼
Chat Service
   │
   │ verify JWT
   ▼
userId

//The chat service should be able to verify the same JWT.
//The chat service doesn't need the user's password or full user record.
```

# ⭐ Possible Web Socket/ Socket.IO approaches for your project

**1. ➡️ Direct microservice connection - independant microservices**

```JS
//OPTION 1: Client (bankapp) connects directly to microservices (independant microservices)
                          ┌─────────────────────┐
                          │     Next.js F-End   │
                          │                     │
                          │       (bankapp)     │
                          └──────────┬──────────┘
                                     │
        ┌────────────────────────────┴───────────────────────────────────┐
        |                                                                |
        |                                                                |
   HTTP / REST                                 (Socket.IO/ WebSocket) <- real-time chat/ real-time communication between a client and a server. (chat.gateway.ts file)
Get balance,users,transactions,etc.            The browser keeps a persistent connection open so the server can push data without waiting for the client to ask.
       |                                                                |
       |                                                                |
       v                                                                v
┌─────────────────────┐                                          ┌──────────────────────┐
│ Main Nest.js API    │                                          │   Chat Microservice  │
│    (bank-api)       │           (messages via RabbitMQ)        │       Nest.js        │
│                     │ ◄───────────────────────────────────────►│     (chat-service)   │
└──────────┬──────────┘                                          └───────────┬──────────┘
           │                                                                 │
           ▼                                                                 ▼
      Main Database                                                      Chat Database

```

- Gateway file needs to handle Direct frontend-to-microservice communication. Not every microservice needs a Gateway file. You only need a Socket.IO Gateway in a microservice if that service needs to handle real-time communication with a client using Socket.IO.
- For example, imagine a banking transaction triggers a notification in the chat-service. Then you need RabbitMQ. Here, RabbitMQ is useful because bank-api needs to communicate with chat-service without directly calling it over HTTP.
- If your frontend connects directly to chat-service, the chat-service must be accessible to the frontend (directly or through a reverse proxy). It also needs to handle its own Socket.IO security:
- JWT authentication: verify the user's token when the socket connects.
- Authorization: verify the user is a participant in the conversation before allowing them to join a room.
- Validation: validate message content and requests.
- Rate limiting: protect against spam and abuse.
- Don't trust a user ID or conversation ID supplied by the browser without verifying it on the server.

**2. ➡️ Single entry point**

```JS
//my Architecture
// Option 2: single entry point - Single entry point is a design choice, not a mandatory best practice.
┌─────────────────────┐
│     Next.js F-End   │
│                     │
│       (bankapp)     │
└──────────┬──────────┘
           │
           |
           |
(Socket.IO/ WebSocket) <- real-time chat/ real-time communication between a client and a server. (chat.gateway.ts file)
The browser keeps a persistent connection open so the server can push data without waiting for the client to ask.
           |
           |
           v
┌─────────────────────┐                                          ┌──────────────────────┐
│ Main Nest.js API    │                                          │   Chat Microservice  │
│    (bank-api)       │           (messages via RabbitMQ)        │       Nest.js        │
│                     │ ◄───────────────────────────────────────►│     (chat-service)   │
└──────────┬──────────┘                                          └───────────┬──────────┘
           │                                                                 │
           ▼                                                                 ▼
      Main Database                                                      Chat Database


//Main backend issues JWT and can pass it to microservices

//Flow:
// 1.User sends a chat message.
// 2.bank-api receives it over WebSocket.
// 3.bank-api forwards the message to the messages microservice via RabbitMQ.
// 4.The microservice stores the message. (The messages service saves it to the database, validates the message, returns success (or emits an event).)
// 5.The microservice notifies bank-api via RabbitMQ.
// 6.bank-api pushes the new message to connected users via WebSocket.
```

- bank-api/chat: Accepts HTTP and Socket.IO/WebSocket requests from clients (bankapp) and forwards them to the microservice (chat-service).

**Microservice Info**

```JS
//if you want you microservice to communicate with other B-end servers using RabbitMQ you need to have controller for RabbitMQ

//in chat-service/src/chat/chat.rmq.controller.ts
Handlers for messages coming from bank-api over RabbitMQ and inoke handlers in chat.rmq.controller
- @MessagePattern = request/response (RPC): bank-api awaits the result
- @EventPattern   = fire-and-forget: bank-api doesn't wait

////////////////////

//in chat-service/src/chat/chat.rmq.controller.ts
//The frontend can get conversations and history from bank-api, which asks the chat service over RabbitMQ.
// This is also what lets bank code post "Transfer completed" into a chat. Nothing changes.

//these are - RabbitMQ message handlers: (@MessagePattern , @EventPattern)
//handles incoming RabbitMQ requests from other backend services
//Your chat-service is listening for a message pattern:   @MessagePattern('chat.message')
//When a message arrives from bank-api and matching that pattern('chat.message') -> NestJS invokes this handler.

//bank-api to chat-service (RabbitMQ): bank-api sends only chat.* patterns, which go to the controller.
// These are server-to-server and trusted, and the controller doesn't check membership for chat.system_message.
// History requests pass userId so ChatService can check membership.

//Because bank-api talks only to the controller, the gateway never needs to handle a message from bank-api.

//RPC -> controller () ->  @MessagePattern('chat.get_history') is an RPC handler that replies to the caller.

//In microservice controller you can use only - @MessagePattern and @EventPattern handlers
//In a controller connected to RabbitMQ, @MessagePattern and @EventPattern are how you receive messages from another back-end service:
//@MessagePattern is RPC. @EventPattern isn't.

Decorator	             |   Style	                   |      Does the sender wait?	           |   Sender uses
@MessagePattern('x')	 |   request/response (RPC)	   |     yes, it gets your return value	   |   client.send('x', data)
@EventPattern('x')	   |   fire-and-forget event	   |     no	                               |   client.emit('x', data)

//The pattern string must match on both sides. For example, bank-api calls send('chat.get_history', ...) and your controller has @MessagePattern('chat.get_history').



// For a service to call another service, it injects a ClientProxy and calls send() or emit(). That's what ChatClientService in bank-api does. So:
// - Receiving side (chat-service): controller with @MessagePattern and @EventPattern.
// - Calling side (bank-api): ClientsModule plus ClientProxy, with no controller needed.
```

## Your chat service can also be a caller. If it ever needed to ask bank-api something, such as "is this user active?", you would register a client in chat-service and call send(). Only the direction changes.

1. than you need to add a file for RabbitMQ to receive this requests

```JS
// bank-api/src/users/users.rmq.controller.ts
@Controller()
export class UsersRmqController {
  constructor(private readonly users: UsersService) {}

  @MessagePattern('bank.get_user')
  getUser(@Payload() data: { userId: string }) {
    return this.users.findPublicProfile(data.userId); // return only the fields chat needs
  }
}

//Register it in that module's controllers: [...].
```

2. bank-api must also consume a queue

bank-api currently only publishes. To receive, main.ts has to become a hybrid app, like chat-service's main.ts:

```JS
//add in bank-api main.ts file to receive requests from another microservice by RabbitMQ
app.connectMicroservice<MicroserviceOptions>({
  transport: Transport.RMQ,
  options: {
    urls: [process.env.RABBITMQ_URL!],
    queue: 'bank_queue',          // a different queue from chat_queue
    queueOptions: { durable: true },
  },
});
await app.startAllMicroservices();
```

3. chat-service needs a client for bank-api

Mirror what ChatClientModule does in bank-api: a ClientsModule registered with queue: 'bank_queue', plus a small service that calls client.send('bank.get_user', { userId }) with a timeout.

Use separate queues

Each service consumes its own queue: chat_queue for the chat service and bank_queue for bank-api. If both listened on the same queue, they would compete for each other's messages and requests would go to the wrong service.

Do you really need the call?

A chat service that calls bank-api couples the two services in both directions. If bank-api is down, chat features that depend on it fail too, and a careless pair of calls can loop. Alternatives are often better:

- Put the data in the JWT. If chat only needs the user's id and display name, add those claims to the token and read them in the gateway. No call is needed.
- Push data from bank-api. bank-api already knows when something changes. It can send an event to chat (such as chat.system_message) or include the names in the payload when it creates a conversation.
- Store a copy. The chat service can keep the few user fields it needs, such as a display name, and update them from events.

Direct chat-to-bank calls are fine for occasional lookups, such as "may user A message user B?". Use a short timeout and handle the failure case.

////////////////////////////////////

As your system grows, you might introduce a reverse proxy or dedicated gateway in front of your services, such as Nginx, Traefik or a cloud-managed gateway.

You don't need to introduce one just to make your current project architecturally correct.

### ✉️ RabbitMQ - is a broker messanger

- Microservices(RabbitMQ) communicate server-to-server, not browser-to-server.
- It is backend-to-backend communication.
- B-end services/servers can communicate with each other using RabbitMQ when/if they need to exchange messages. (Notify bank-api of a chat-related event, Request chat history or create a conversation, etc.) RabbitMQ can be involved if the chat-service needs to notify another backend service, for example, to trigger a banking-related notification or record an event.
- RabbitMQ is not mandatory in a microservices architecture. You can avoid RabbitMQ entirely if your frontend connects directly to the microservices and your microservices don't need to communicate with each other. If the services don't need to exchange information with each other, RabbitMQ may not be necessary.
- If you want to demonstrate asynchronous communication, event-driven architecture and decoupling between backend services/servers, keeping RabbitMQ is a good architectural choice.
- bank-api and chat service (they are 2 b-end servers) and they listen for messages or events using RabbtiMQ messanger broker.
- use chat.rmq.controller.ts -> to listen RabbitMQ messages from bank-api service. use **@MessagePattern** and **@EventPattern**
- Message handlers **@MessagePattern()** from chat-service/controller (mocroservice) receive the request from bank-api and --> forward the request to chat-service/service.
- @MessagePattern() - These are the microservice equivalent of controllers in usual B-end controler (bank-api) where you create HTTP routes.
- **@MessagePattern('x')** - pattern is managing Request-response
- **@EventPattern('x')** - pattern Fire-and-forget event, no return value needed
- messages focuses solely on chat-related business logic and data storage.
- If you later replace TCP with RabbitMQ, your frontend doesn't need to change.
- RabbitMQ alternatives: TCP, Kafka, NATS

- RabbitMQ allows bank-api and chat-service to communicate. bank-api and chat-service send messages/communicate through RabbitMQ
- RabbitMQ is the messaging system that allows your two NestJS applications to communicate with each other.
- RabbitMQ is a Message broker — delivers messages between 2 NestJS applications
- RabbitMQ is the system carrying the message.
- a message broker is a middleman that receives messages from one application and delivers them to another application.
- RabbitMQ = delivery system. bank-api → RabbitMQ → chat-service (communication between 2 servers)
- in RabbitMQ microservice you have:
  - Validation with pipes (ValidationPipe works on payloads)
  - Guards / interceptors / exception filters (there’s RpcException instead of HttpException)
  - Dependency Injection and testing like any normal Nest app
  - Context objects (RmqContext, KafkaContext) for manual ack/nack, headers, partitions, etc.

- If you want your B-end server (bank-api) to send messages/events to different B-end server using RabbitMQ -> then Register "ClientProxy" in bank-api/src/chat-client/chat.module.ts -> then you can use RPC -> client.send('pattern', data) request-response and client.emit('pattern', data) fire-and-forget event (see exaple below)
- chat-client.module.ts and chat-client.service.ts are the RabbitMQ client that bank-api uses to call the chat service
- If you want to read/listen messages that were sent from another B-end server, you need to register RabbitMQ Microservice connection in chat-microservice/src/main.ts
- If you want to use gateway.ts file in your B-end server as Dependency Injection -> Register the GATEWAY in your chat-service/src/chat Module (see example below)

```JS
//Bank/chat-service/src/chat/chat.module.ts
...
providers: [ChatGateway, ChatService], // Socket.IO gateway + business logic
```

For example: bank-api ──send message──> RabbitMQ ──send message──> chat-service (chat-service send a response back to bank-api through RabbitMQ -> then bank-api controller return the message to NEXT.js)

our two NestJs applications could be:
-On the same computer.

- On different servers.
- In different Docker containers.
- On different cloud machines.

To send and listen/receive messages within RabbitMQ you have to register RabbitMQ to post and listen/receive messages.

1. To send messages using RabbitMQ

Register RabbitMQ in your @Module (bank-api/chat/chat.module.ts) :

```JS
@Module({
  //This code is telling your bank-api: "Create a RabbitMQ connection so I can send messages to my chat-service microservice."
  imports: [
    ClientsModule.registerAsync([
      {
        name: CHAT_SERVICE,
        imports: [ConfigModule],
        inject: [ConfigService],
        useFactory: (config: ConfigService) => ({
          transport: Transport.RMQ,
          options: {
            urls: [config.getOrThrow<string>('RABBITMQ_URL')],
            queue: config.get<string>('RABBITMQ_CHAT_QUEUE', 'chat_queue'), // must match chat-service's queue
            queueOptions: { durable: true },
            persistent: true, // messages survive a RabbitMQ restart
          },
        }),
      },
    ]),
  ],
  controllers: [ChatClientController], // REST endpoints for the frontend
  providers: [ChatClientService],
  exports: [ChatClientService], // lets other bank modules (e.g. transactions) post system messages
})
export class ChatClientModule {}
```

2. To listen/receive messages using RabbitMQ from different B-end server

to read/listen messages that were sent from different B-end server using RabbitMQ i need to register RabbitMQ

Register RabbitMQ in main.ts

```JS
app.connectMicroservice<MicroserviceOptions>({
transport: Transport.RMQ,
options: {
urls: [config.getOrThrow<string>('RABBITMQ_URL')],
queue: config.get<string>('RABBITMQ_QUEUE', 'chat_queue'), // must match bank-api's queue name
queueOptions: { durable: true },
noAck: false, // manual ack, handlers in chat.rmq.controller.ts ack/nack
prefetchCount: 10,
},
});
```

///////////////

1. ClientsModule is the sending side, but it still gets RPC replies

It gives you a ClientProxy, which has two methods:

- client.emit('chat.system_message', dto) is fire-and-forget, matching @EventPattern. Nothing comes back.
- firstValueFrom(client.send('chat.get_history', dto)) is request/response, matching @MessagePattern. The reply comes back to bank-api through a temporary reply queue that Nest sets up for you.

So bank-api can receive the answer to its own send() calls. What it can't do is receive messages that another service initiates, because ClientsModule doesn't consume any queue and has no handlers.

2. connectMicroservice is the listening side

To receive messages started by someone else, you need the server side, which is what you wrote:

```JS
app.connectMicroservice<MicroserviceOptions>({ transport: Transport.RMQ, options: {...} });

await app.startAllMicroservices();
```

Together with @MessagePattern/@EventPattern controllers, that makes the app consume that queue. That snippet belongs in the chat service's main.ts, since the chat service is the one receiving from bank-api. Bank-api doesn't need it today, because it only sends.

3. If bank-api ever needs to receive from the chat service

For example, chat telling bank-api "user opened a conversation", you need the mirror image, with a separate queue:

- bank-api: connectMicroservice listening on bank_queue, plus handlers
- chat-service: a ClientsModule entry that sends to bank_queue

Don't point both services at the same queue to listen. RabbitMQ round-robins a queue's messages between its consumers, so each service would randomly steal the other's messages.

**Two things in your config:**

1. The queue name comes from different env vars: RABBITMQ_CHAT_QUEUE in bank-api and RABBITMQ_QUEUE in chat-service. They happen to share the 'chat_queue' default. If you set only one of them, the names stop matching and messages pile up in a queue nobody reads. Use the same variable name in both, or set both explicitly.
2. If you want global pipes, interceptors or guards to apply to the microservice handlers, pass { inheritAppConfig: true } as the second argument to connectMicroservice. You're fine without it for now, because you put @UsePipes directly on the controller.

---

- RPC is not RabbitMQ.
- RPC - A communication pattern where one application requests something from another application and expects a response.
- this.rpc() - method that uses RabbitMQ request/response communication.
- RPC - stands for Remote Procedure Call.
- RPC is a communication pattern, You can use RPC over other communication technologies such as HTTP.
- RPC stands for Remote Procedure Call. It means calling a function that runs in another program, as if it were a normal function in your own code.
- bank-api service Sends RPC request via RabbitMQ ->to RabbitMQ

---

- Notice that your bank-api doesn't need to know how the chat service creates conversations or which database tables it uses.
- That is a benefit of microservices: each service manages its own responsibilities.

- Event- Fire-and-forget event: chat-service saves it and pushes it live to connected sockets. Call from any bank module, e.g. after a transfer completes.
- This is NOT RPC. This is an event.

#### What's the difference?

Imagine a customer makes a bank transfer. You want to send a message into their chat: Your transfer of £100 was successful.
Your bank API sends an event:
{
"conversationId": "conversation-456",
"content": "Your transfer of £100 was successful."
}

Using:chat.system_message
The chat service receives the event, saves the message and can broadcast it to connected users.

////

However, there's an important production consideration: emit() does not guarantee that a system message will be saved successfully. For important banking notifications, you should eventually implement reliable event delivery, such as a transactional outbox and retry handling.
For example, if a transfer succeeds but RabbitMQ is unavailable, you don't want the notification to disappear permanently.

In your project

- When the frontend asks bank-api for the chat history, bank-api doesn't have the data, because it lives in the chat service's database. So:
  bank-api puts a request message on RabbitMQ: "give me the history of conversation X".
- chat-service picks it up, reads its database, and sends the answer back.
- bank-api receives the answer and returns it to the frontend.

1. when bank-api send a request to chat-service (for example to: chat.get_history)-> The word "RPC" here means that bank-api waits (await) for the reply, because it needs the data to finish the HTTP request.
2. RabbitMQ delivers the request to chat-service. The request goes to the chat service's queue.
3. chat-service processes it. It queries Postgres B for the messages.
4. chat-service returns the result. The result travels back through RabbitMQ.
5. bank-api receives the result. The controller returns the messages to the frontend.

---

Why the 5-second timeout exists
Since bank-api is waiting on another program, that program might be down or stuck. Without a limit, the user's request would hang forever. The timeout gives up after 5 seconds and returns an error (504 Gateway Timeout) instead.
The other kind: events
postSystemMessage is not RPC. bank-api sends it and moves on without waiting for a reply, because it doesn't need an answer. "Transfer completed" just has to reach the chat eventually.
So the rule of thumb is that you use RPC when you need an answer back (history, list of conversations), and an event when you only need to tell the other service that something happened.

# 🧿 Both options are used very often (to have bank-api is the single entry point OR client (bankapp) direct connection to microservice)

The question is where you want to place the boundary between your frontend and backend services, and what trade-offs you're willing to make

Both approaches are valid. Choose based on ownership, scalability, security boundaries and operational complexity rather than assuming that one is inherently superior.

### ❓ How identify what microservie Option am i using?: bank-api is the single entry point OR client (bankapp) direct connection to microservice?

it depends where you put gateway file (that is responsible for Socket.IO/ WebSocket) ?

- if you put it in bank-api (main B-end) only it is a single entry point (chat-service is not directly accessed by the frontend). The frontend knows only about bank-api server which is entry point.
- if in frontend connection directly to microservice (chat-service) without other B-end server. The frontend knows about and connects to more than one backend service.

One of the easiest ways to identify which architecture you're using is to look at where the frontend connects and which services receive those connections. Where you put the ChatGateway is a major part of determining the architecture for real-time communication, but it isn't the only factor.

### Another option How can you check what your project is currently using?

A. Check your Next.js frontend - Search your bankapp project for:

```JS
io(
//or:
io.connect(

//For example, if you find:
const socket = io('http://localhost:3001/chat');

//That tells you the frontend connects directly to the service listening on that endpoint. You need to identify which application is running on port 3001.

--------------------
//If you find:
const socket = io('http://localhost:3000/chat');
//and port 3000 is your bank-api server, the frontend is connecting to bank-api.
```

B. Check your bank-api

```JS
//Look for:
@WebSocketGateway()
//or
@WebSocketGateway({
  namespace: '/chat',
})
```

**❗One exception!!!!**

You could physically put your Gateway inside chat-service, but use Nginx, a cloud gateway or another reverse proxy so the frontend only sees one public endpoint. In that case, chat-service owns the Gateway, but the frontend still uses a unified entry point.

Therefore, the location of the Gateway alone doesn't always determine whether your architecture has a single entry point. The frontend's actual network connections and routing determine that.

## ⭐ Single entry point (bank-api)

- when you use Single entry point , bankapp only knows about bank-api; it doesn't need to know microservices exist.
- bank-api is the single entry point for authentication, authorization, REST endpoints, and WebSocket connections, Rate limiting, API versioning.Keeping clients connected only to bank-api makes your architecture easier to secure and maintain

```JS
1. bank-api is the entry point for the frontend.
2. bank-api handles HTTP requests and Socket.IO connections. (Chat Gateway)
3. bank-api authenticates the client and applies the relevant authorization checks. (controller and service)
4. bank-api communicates with chat-service through RabbitMQ.
5. chat-service handles chat business logic and database operations.
6. The frontend does not connect directly to chat-service. (because we don't have gateway file in chat-service to connect bankapp to chat-service)

//Notice: Socket.IO stays between bankapp and bank-api. RabbitMQ stays between bank-api and chat-service.
```

### ✅ Advantages to have bank-api is the single entry point

- Centralized entry point: The frontend doesn't need to know about your internal microservices.
- Centralized authentication: You can authenticate HTTP and Socket.IO clients at the API boundary.
- Centralized policies: Rate limits, logging, monitoring, CORS and other common policies can be applied at a shared boundary.
- Internal services are less exposed: Chat-service doesn't need to be publicly accessible directly to the frontend.
- Simpler frontend: Your frontend communicates with one backend-facing endpoint.
- More control over internal changes: You can change the internal chat-service implementation without necessarily changing the frontend.

### ❌ Disadvantages to have bank-api is the single entry point

- bank-api becomes more responsible and may become overloaded with unrelated concerns if you don't organize it properly.
- Every chat message request may involve a RabbitMQ round trip before the message can be persisted.
- If the Gateway waits for chat-service before broadcasting, network latency between services affects the real-time experience.
- Socket connections consume resources in bank-api.
- If bank-api becomes unavailable, the frontend's chat connection may be affected, even if chat-service itself is healthy.
- You must carefully handle broadcasting messages, reconnecting clients and scaling Socket.IO across multiple bank-api instances.

**The biggest architectural trade-off:** bank-api becomes the bridge for all chat real-time traffic. It doesn't make the architecture wrong, but it introduces an extra hop and makes bank-api responsible for maintaining those connections.

Even if you put the Gateway in bank-api, I would still require chat-service to validate permissions for chat operations. Then ->

📍 in bank-api:

- Is this JWT valid?
- Who is this user?
- Is this connection authenticated?

📍 chat-service:

- Does this user belong to this conversation?
- Is this user permitted to send this message?
- Is this conversation active?

Authentication identifies the user. Chat-service still protects the chat data and enforces its own permissions.

For a banking application, I would not trust the Gateway alone to enforce conversation membership. The service that owns the data should enforce access to it.

## ⭐ Bankapp connects directly to chat-service

Here, bankapp connects to:

- bank-api for banking operations, authentication endpoints, transactions, accounts, etc.
- chat-service for Socket.IO real-time communication.

### ✅ Advantages

- Chat-service owns its real-time functionality: It manages its own Socket.IO connections, rooms, events and message delivery.
- Less real-time traffic through bank-api: Chat messages don't need to pass through the main API.
- Independent scaling: You can scale chat-service and its Socket.IO connections separately from banking API traffic.
- Less responsibility for bank-api: It doesn't need to maintain chat-specific socket connections.
- Natural ownership: Chat-service owns chat functionality from end to end, including live communication

### ❌ Disadvantages

- The frontend must know about an additional backend endpoint.
- Chat-service needs a secure client-facing connection and authentication strategy.
- You need to configure public exposure, CORS, connection security and network policies.
- Authentication configuration may be duplicated or shared through a common authentication mechanism.
- You still need authorization in chat-service.
- If you later have multiple frontend-facing services, you may need an API gateway, reverse proxy or service routing layer to avoid exposing a complicated collection of endpoints.

This is also a good architecture. It is not inherently less secure or less professional than the single-entry-point architecture.

## ⁉️ When to use cleint (F-end) directly connects to microservice

If chat becomes a high-traffic feature with many concurrent Socket.IO connections, independently scaled infrastructure, and a separate operational lifecycle, I would consider moving the Socket.IO Gateway to chat-service.

The frontend could then connect directly to chat-service, or connect through a reverse proxy that routes chat traffic to it. You would not have to redesign your entire banking backend to make that change.

#### What does .emit(...) in bank-api service ?

```JS
  postSystemMessage(conversationId: string, content: string) {
    this.client.emit('chat.system_message', { conversationId, content });
  }

//This tells Socket.IO: Find all connected sockets in this room and send them the system_message event containing this content
//The frontend listens for that event and updates its chat UI.
```

```JS
//❌ Bad example
bankapp
   │
   ├──► bank-api
   ├──► messages
   ├──► notifications
   └──► payments

// Now you have to implement in every microservice:

// -JWT authentication
// -Authorization
// -CORS
// -Rate limiting
// -Logging
// -API versioning
// -Security headers
// -Monitoring
```

#### Imagine your chat service goes down.

Your users should ideally still be able to:

- Log in.
- View their bank accounts.
- Make transfers.
- View transactions.
  Only the chat functionality should become unavailable.

That's one of the main benefits of microservices.

# ⭐ RPC Vs. Event

```JS
//The important difference:
RPC – send()	                  |           Event – emit()

Expects a response	            |        Doesn't expect a response
Waits for the result	          |        Doesn't wait for the result
Used for retrieving history     |        Used for notifying about events
Used for listing conversations	|        Used for system messages
Has your 5-second timeout	      |        No response timeout in this method

//However, there's an important production consideration: emit() does not guarantee that a system message will be saved successfully. For important banking notifications, you should eventually implement reliable event delivery, such as a transactional outbox and retry handling.

// For example, if a transfer succeeds but RabbitMQ is unavailable, you don't want the notification to disappear permanently.


---------------------------------------

//Here's the rule I recommend remembering:
//--> use RPC
//If you need an answer
Examples:
- Get chat history.
- List conversations.
- Create a conversation and receive its ID.

Use client.send()


//--> useEvent
//If just need to notify another service

Examples:
- Transfer completed.
- New transaction notification.
- Account activity notification.

Use client.emit()
```

# What is the difference between send() and emit()?

I use both in Bank app

```JS
this.client.send('chat.get_history', data);

RPC:
- Sends a request.
- Expects a response.
- You wait for the response.
```

```JS
this.client.emit('chat.system_message', data);

Event:
- Sends an event.
- Doesn't wait for a response.
- The other service processes it independently.
```

```JS
	                              send()	              |    emit()

Communication style	        Request/response	        |    Event
Expects response	               Yes	                |    No
Waits for result	               Yes	                |    No
Example	                      Retrieve messages	      |    Notify about transfer
RabbitMQ	                Yes, in your configuration	|    Yes, in your configuration
```

---

# Difference between WebSocket and Socket.IO

As a software developer, think of WebSocket as the technology (protocol) and Socket.IO as a library built on top of real-time communication technologies.

Both allow your frontend and backend to communicate in real time without repeatedly sending HTTP requests.

**Remember this simple analogy:**

- WebSocket = Building your own car engine. (it allows to have full control over communication)
- Socket.IO = Getting a ready-made engine with additional features. (library, use already made solutions)

1. What is WebSocket?

WebSocket is a communication protocol that creates a persistent, two-way connection between the client and server.

Normally, with HTTP:

1.Client sends a request.
2.Server sends a response.
3.Connection/request finishes.
4.Client needs to send another request.

With WebSocket:

1.Client connects to the server.
2.Connection stays open.
3.Client can send messages anytime.
4.Server can also send messages anytime.

Example:

Imagine you're building a chat application.

- User A sends: "Hello".
- Server immediately sends that message to User B.
- User B receives it without refreshing the page.

WebSocket makes this possible.

2. What is Socket.IO?

Socket.IO is a JavaScript library that makes real-time communication easier to implement.

It provides additional features on top of low-level real-time transports.

For example:

- Automatic reconnection if the connection drops.
- Sending messages using events.
- Rooms and namespaces.
- Broadcasting messages to multiple users.
- Acknowledgements (confirming that a message was received).
- Fallback to HTTP long-polling when WebSocket isn't available.

**Main differences**

Socket.IO handles many communication details for you.

```JS
Feature                   WebSocket                     Socket.IO

Type                  Communication protocol          JavaScript library
Connection            Persistent, two-way             Persistent, two-way
Reconnection          Implement yourself              Built-in
Rooms                 Implement yourself              Built-in
Broadcasting          Implement yourself              Built-in
Events                Custom implementation           Built-in
Fallback              No built-in fallback            HTTP long-polling
Performance           Lightweight protocol            Additional overhead
Ease of use           More manual work                Easier to develop
```

# Code difference between WebSocket and Socket.IO

**Using native WebSocket:**

```JS

//Server:
//javascript
const WebSocket = require("ws");

const wss = new WebSocket.Server({ port: 3000 });

wss.on("connection", (ws) => {
    ws.on("message", (message) => {
        console.log(message.toString());
        ws.send("Hello from server");
    });
});

----------------

//Client:
//javascript
const socket = new WebSocket("ws://localhost:3000");

socket.onopen = () => {
    socket.send("Hello server");
};

socket.onmessage = (event) => {
    console.log(event.data);
};

```

**Using Socket.IO:**

```JS
//Server:
//javascript
const { Server } = require("socket.io");

const io = new Server(3000, {
    cors: {
        origin: "*"
    }
});

io.on("connection", (socket) => {
    socket.on("message", (data) => {
        io.emit("message", data);
    });
});

--------------------------------

//Client:
//javascript

import { io } from "socket.io-client";

const socket = io("http://localhost:3000");

socket.emit("message", "Hello server");

socket.on("message", (data) => {
    console.log(data);
});
```

**When should you use which?**

1.Choose WebSocket

When you need lightweight communication

- Real-time gaming.
- Live financial data.
- Custom real-time communication protocols.
- When you want full control over communication.

  2.Choose Socket.IO

When you want ready-made real-time features

- Chat applications.
- Live notifications.
- Multiplayer applications.
- Live dashboards.
- Applications with rooms and broadcasting.

**One very important thing to remember --> Socket.IO is NOT the same as WebSocket.**

They are not directly compatible.

For example:

- A native WebSocket client cannot directly communicate with a Socket.IO server.
- A Socket.IO client cannot directly communicate with a normal WebSocket server.

Why? Because Socket.IO uses its own protocol on top of its transport layer, which may use WebSocket or HTTP long-polling.

/////////////////////////////////

# Socket.IO and RabbitMQ

One thing to remember: Socket.IO and RabbitMQ have different jobs.

- RabbitMQ communicates between your backend services.
- Socket.IO communicates between your backend and connected frontend clients in real time.

For example, when a customer sends a chat message:

1. Next.js sends a Socket.IO event.
2. Your WebSocket gateway authenticates the user.
3. The chat service processes and saves the message.
4. The chat service broadcasts the message to the recipient through Socket.IO.
5. The recipient sees the message without refreshing the page.

Typing indicators can also be sent through Socket.IO without necessarily saving anything in PostgreSQL.

```JS
//The three things to remember

RabbitMQ = the messenger that transports messages between your backend applications.
RPC = a communication pattern where one application requests something from another and waits for a reply.
@MessagePattern('chat.get_history') = the handler inside chat-service that receives the matching RabbitMQ request.
```

///////////////////////////////////

# RabbitMQ (message-broker)

- RabbitMQ connect 2 B-end servers, allow them to communicate
- Your two backend servers don't have to directly connect to each other's application code.
- bank-api connects to RabbitMQ.
- chat-service connects to RabbitMQ.
- RabbitMQ delivers messages between them.

B-end servers could even be running on two different physical servers in different locations.

```JS
//flow

this.rpc('chat.get_history') //from bank-api - chat-client.service
  ↓
@MessagePattern('chat.get_history') //in chat-service controller

------------------------------------------------

//When you execute this from bank-api:
this.rpc('chat.get_history', {
  userId,
  conversationId,
  limit,
  before,
});

//It eventually executes:
this.client.send('chat.get_history', data);
  ↓
//RabbitMQ delivers the message to your chat-service, and NestJS dispatches it to the matching handler:
@MessagePattern('chat.get_history')

//The @MessagePattern('chat.get_history') handler is the receiver of your request.
```

```JS
Your bank-api might need to directly communicate with your chat-service using HTTP requests.
//bank-api ─────HTTP request─────> chat-service

But RabbitMQ gives you another way to communicate.
//Instead of directly calling the other service, bank-api sends a message to RabbitMQ.

RabbitMQ is useful because it:

Purpose	                        Simple explanation
Decoupling	                    bank-api doesn't need to know the internal implementation of chat-service.
Message delivery	              It routes messages to the appropriate service/queue.
Buffering	                      Messages can wait in a queue until a consumer processes them.
Asynchronous communication	    A sender can send a message without waiting for a response.
Request/response	              Services can send a request and receive a response through RabbitMQ.
Resilience	                    With suitable queue configuration, persistence and retry handling, messages can survive some failures.
```

# Flow of Next.js -> Nest.js bank-api -> chat-service

```JS
The complete request/response journey
1. Next.js requests chat history through HTTP.
2. ChatClientController authenticates the user and extracts the user ID.
3. ChatClientController calls ChatClientService.getHistory().
4. getHistory() calls your rpc() helper.
5. rpc() uses ClientProxy.send() to send a RabbitMQ request.
6. RabbitMQ delivers the request to the --> chat-service controller.
7. @MessagePattern('chat.get_history') receives the request.
8. The chat service queries Postgres B.
9. The chat service returns the messages through RabbitMQ.
10. bank-api receives the response.
11. The HTTP controller returns the messages to Next.js.
```

# chat-service/src/chat/chat.gateway.ts file

**This Gateway is the bridge between your frontend (bankapp) and your chat-service.**

This file is the real-time chat communication layer of your chat-service. It allows your Next.js frontend (bankapp) to connect to your NestJS chat microservice using Socket.IO.

gateway job is to:

- Connect users (bankapp) to the chat server.
- Authenticate users using JWT.
- Allow users to join chat rooms.
- Send and receive messages instantly.
- Notify other participants when someone is typing.
- Ensure only chat participants can access their conversations.

chat.gateway.ts would handle:

- Socket.IO connection and disconnection.
- JWT authentication when a socket connects.
- Joining and leaving conversation rooms.
- Receiving send_message events.
- Calling ChatService to persist messages.
- Broadcasting new_message events.
- Typing indicators.
- Read receipt events.

///

chat.gateway.ts file - Socket.IO live communication
Your Socket.IO gateway might receive an event: join_conversation OR send_message
The gateway is essentially the entry point for real-time communication.

When the bank-api service emits send_message, the gateway must: Retrieve the authenticated user ID from the socket, Validate the message data, Verify conversation membership.

chat.gateway.ts - Handles Socket.IO connections, events, rooms, live message delivery

The gateway authenticates the socket's JWT and checks membership.

chat.gateway.ts -> send request futher down to chat.service.ts (to interact with Chat Database)

# What are queues in RabbitMQ?

In simple words, a queue is a place where RabbitMQ holds messages until a service receives and processes them.

Think of a queue like a postbox.

- bank-api puts a message into the postbox.
- RabbitMQ holds or delivers the message.
- chat-service collects and processes the message.

Messages wait in "RabbitMQ Queue" until a consumer (chat-service) processes them. A queue is not your chat-service itself. It's a message-holding mechanism managed by RabbitMQ.

In your NestJS configuration, you might have:

```bash
queue: 'chat_queue'
```

That means your services use a configured RabbitMQ queue, rather than necessarily creating one queue per message pattern.

```JS
Concept                               |    Analogy

chat_queue                            |    Postbox
chat.get_history                      |    Label/instruction on the letter
@MessagePattern('chat.get_history')   |    The worker that recognises that instruction
```

### Where do I see queues?

If you run RabbitMQ with its Management Plugin enabled, you can usually open:

http://localhost:15672

Then go to Queues and Streams.

You can see queue names, messages waiting, consumers, delivery rates and more.

---

We will take as example my - BANK application

# 🧠 There are actually 3 common ways to connect services

```JS
🟢 1. Simple HTTP (most common starting point)

Your main app calls chat service like:

POST http://chat-service/messages

👉 Pros:

-simple
-easy to debug
-no extra infrastructure
👉 This is how most systems start

🔵 2. WebSockets (for real-time chat)

Chat service exposes:

-WebSocket server
-Main app doesn’t “call” it directly:

frontend connects to chat service
👉 Very common for chat systems

🟣 3. Message brokers (advanced)

Using:
-RabbitMQ
-Apache Kafka

👉 Used when:
-high scale
-async processing
-event-driven systems

Example:
“message sent” event → notify other services


// “Microservices = must use Kafka”
// ❌ Wrong
// 👉 You only introduce message brokers when:
// you need async processing
// or scaling demands it



RabbitMQ / Kafka send messages/data between your main application and chat application
👉 Yes — but only in a specific way

They don’t replace normal API calls, and they’re not the primary way chat messages themselves flow.

🧠 What RabbitMQ / Apache Kafka actually do

They are used for:
👉 asynchronous communication via events

Not:
👉 direct request/response like REST




// 🧠 Simple analogy
// HTTP/WebSocket = phone call (instant answer)
// RabbitMQ/Kafka = email/newsletter (you react later)

//RabbitMQ / Apache Kafka can pass data between services
// ⚡ When you actually need RabbitMQ / Kafka
// Use them when:
// -systems must be decoupled
// -you don’t need immediate response
// -you have multiple consumers of the same event
// -high scalability is required

// 🚫 When NOT to use them
// Don’t use for:
// -sending chat messages
// -fetching conversations
// -basic CRUD
👉 That’s what APIs are for
```

```JS
🔄 Two types of communication (very important)

🟢 1. Synchronous (normal flow)

Used when you need an immediate response.

Example:

Frontend → Chat Service → save message → return OK

👉 Uses:
    - HTTP (REST)
    - or WebSockets

🟣 2. Asynchronous (event-driven)

- Used for side effects.

Example:
Chat Service → "message_sent" event → RabbitMQ/Kafka → other services react
```

```JS
🔥 Real example in your system

User sends a message

-Step 1 (main flow)

Frontend → Chat Service (HTTP/WebSocket)
           → save message in chat DB

👉 NO RabbitMQ/Kafka here


-Step 2 (optional events)
Chat service publishes event:

"message_sent"

Then:

Notification service → sends email/SMS
Analytics service → logs activity
Audit service → records action
👉 THIS is where RabbitMQ / Apache Kafka are used
```

💡 One more subtle point.
When you split services:

👉 You lose JOINs across services
So instead of:

JOIN customers + messages
You do:

- API call to get customer
- API call to get messages

```JS
//Recommended architecture (practical)
Bank/
  bankapp (Next.js)
  bank-api (Nest.js - main API / gateway)
  chat-service (Nest.js microservice)

// Flow:
// Frontend → bank-api
// bank-api → chat-service (HTTP or messaging)
// chat-service handles WebSockets for real-time chat



// User identity sync problem
// Your chat-service “doesn’t manage users” — good.
// But then: 👉 How does it know users exist?

// You need one of these:

// -Option A (simplest)
//     -chat-service trusts JWT only
//     -extracts userId from token
//     -does NOT store users locally
// -Option B (better for scale)
//     -bank-api emits events:
//         -UserCreated
//         -UserDeleted
// -chat-service maintains its own lightweight user table
// 👉 This avoids calling bank-api constantly.
```

---

# why I need to use message broker such as RabbitMQ if can use simple HTTP connection between you B-Ends , what are the difference and advantages?

This is an important concept when designing a microservices architecture.

The simple answer is:
HTTP is used to communicate between services. RabbitMQ is used to send, store, distribute, and manage messages between services reliably and asynchronously.

You don't always need RabbitMQ. For simple applications, HTTP is often enough. But as your application grows, RabbitMQ solves problems that ordinary HTTP communication doesn't solve easily.

Let's understand with a real-world example.

1. **Communication using HTTP (without RabbitMQ)**

Imagine you have an e-commerce application with three backend services:

- Order Service
- Payment Service
- Email Service

A customer places an order.

The Order Service needs to:
1.Save the order.
2.Process the payment.
3.Send a confirmation email.

Using HTTP, the Order Service calls the other services directly.

![pic06](https://github.com/Julian22222/PRACTICE/blob/main/Notes/IMG/http_requests.jpg)

```JS
//Example:
//javascript
// Order Service

async function createOrder(order) {
    await saveOrder(order);

    await fetch("http://payment-service/pay", {
        method: "POST",
        body: JSON.stringify(order)
    });

    await fetch("http://email-service/send", {
        method: "POST",
        body: JSON.stringify(order)
    });

    return "Order completed";
}
```

Seems simple, right? But there are some problems.

**Problems with direct HTTP communication**

Problem 1: Dependency

- Your Order Service depends on Payment Service and Email Service.
- If the Email Service is down, your HTTP request might fail or time out.

Problem 2: Performance

- The Order Service has to wait for the other services to respond.

```JS
//For example:

Operation         Time

Save order        100 ms
Process payment   500 ms
Send email        1,000 ms
Total             1,600 ms

//The customer might have to wait 1.6 seconds.
```

Problem 3: Traffic spikes

- Imagine 10,000 customers place orders at the same time.
- Your Payment Service and Email Service might receive thousands of requests simultaneously.
- They could become overloaded.

Problem 4: Reliability

- What happens if the Order Service successfully saves an order but the Email Service is temporarily unavailable?
- You need to implement retry mechanisms, error handling, and possibly a system to recover failed operations.

2. **Communication using RabbitMQ**

- Now let's introduce RabbitMQ. RabbitMQ is a message broker.
- Think of it as a post office between your backend services.
- Instead of directly calling other services, your Order Service sends messages to RabbitMQ.
- Other services receive those messages when they are ready.

![pic07](https://github.com/Julian22222/PRACTICE/blob/main/Notes/IMG/rabbitMQ_requests.jpg)

The workflow:

1. Customer places an order.
2. Order Service saves the order.
3. Order Service publishes an OrderCreated message to RabbitMQ.
4. RabbitMQ stores/routes the message in a queue.
5. Payment Service consumes the message.
6. Email Service consumes the message.
7. Both services process their tasks independently.

```JS
//Example:
//Order Service (Producer)
//javascript

await saveOrder(order);

channel.publish(
    "orders",
    "order.created",
    Buffer.from(JSON.stringify(order))
);

return "Order created";

-------------------------

//Email Service (Consumer)
//javascript
channel.consume("email_queue", (msg) => {
    const order = JSON.parse(msg.content.toString());
    sendConfirmationEmail(order);
    channel.ack(msg);
});

-------------------------

//Payment Service (Consumer)
//javascript
channel.consume("payment_queue", async (msg) => {
    const order = JSON.parse(msg.content.toString());

    await processPayment(order);
    channel.ack(msg);
});
```

Notice something important:

- The Order Service doesn't need to wait for the Email Service to finish sending an email.
- It publishes a message and continues.
- That's called asynchronous communication.

3. **HTTP vs RabbitMQ: Main differences**

```JS
Feature                         HTTP                                              RabbitMQ

Communication                 Usually direct                                    Through a broker
Communication style           Usually synchronous                               Usually asynchronous
Coupling                      Services know each other's endpoints              Producers don't need consumer endpoints
Message storage               No built-in message queue                         Queues can store messages
Retry                         You implement it                                  Supports redelivery and retry patterns
Traffic spikes                Services handle incoming load                     Queues can buffer messages
Service availability          Caller often needs receiver available             Consumer can process messages later
Load balancing                Usually through HTTP infrastructure               Competing consumers
Complexity                    Simple                                            More infrastructure and configuration

//One important clarification: HTTP can also be asynchronous from your application's perspective, and you can build retries and queues around HTTP. RabbitMQ simply provides these messaging capabilities as a dedicated system.
```

4. **The biggest advantage: Decoupling**

This is probably the most important reason to use RabbitMQ.

Imagine your application grows.

![pic08](https://github.com/Julian22222/PRACTICE/blob/main/Notes/IMG/without_rabbitMQ.jpg)

Now imagine you want to add:

- SMS Service
- Inventory Service
- Analytics Service
- Notification Service

You need to modify your Order Service to call more services.

### With RabbitMQ:

![pic09](https://github.com/Julian22222/PRACTICE/blob/main/Notes/IMG/with_rabbitMQ.jpg)

- Now the Order Service doesn't need to know who is consuming its messages.
- You can add another consumer without changing the Order Service.
- This is called loose coupling.

5. **Another big advantage: Handling traffic spikes**

- Imagine your application normally receives 100 orders per second.
- Suddenly, during Black Friday, it receives 10,000 orders per second.

Without a message broker:

- Payment Service receives huge traffic.
- Email Service receives huge traffic.
- Services may become overloaded.
- Requests may time out.

With RabbitMQ:

- Order Service publishes messages.
- RabbitMQ queues them.
- Payment Service processes messages at its own speed.
- Email Service processes messages at its own speed.

For example:

![pic10](https://github.com/Julian22222/PRACTICE/blob/main/Notes/IMG/traffic.jpg)

Important: RabbitMQ doesn't magically increase processing capacity. It helps manage the workload, but if messages arrive faster than consumers can process them for too long, queues will keep growing.

6. **When should you use HTTP and when RabbitMQ?**

Here's how I would decide when designing a microservices application.

```JS
Scenario                                              Recommended

Get user profile                                      HTTP
Fetch product details                                 HTTP
Validate login credentials                            HTTP
Calculate shipping price and return immediately       HTTP
Send confirmation email                               RabbitMQ
Process background jobs                               RabbitMQ
Generate PDF reports                                  RabbitMQ
Process thousands of events                           RabbitMQ
Notify other services about an order                  RabbitMQ
Process payment asynchronously                        RabbitMQ, with proper payment state handling


// A practical rule:
// - If you need an immediate answer, use HTTP.
// - If you want to tell another service that something happened and let it process the work independently, use RabbitMQ.
```

7. **Can we use BOTH HTTP and RabbitMQ?**

Absolutely! In fact, this is a very common architecture.

For example:

![pic11](https://github.com/Julian22222/PRACTICE/blob/main/Notes/IMG/diagram.jpg)

Imagine a customer places an order:

- Frontend calls Order Service using HTTP.
- Order Service saves the order.
- Order Service publishes OrderCreated to RabbitMQ.
- Payment Service processes the payment.
- Inventory Service updates stock.
- Email Service sends confirmation.

```JS
//The frontend gets an immediate response:
//json
{
  "orderId": 123,
  "status": "PENDING"
}
```

- Later, when payment processing finishes, the order status changes to CONFIRMED or FAILED.
- The frontend can retrieve the updated status using HTTP or receive a real-time update through WebSocket or Socket.IO.
- This combines the advantages of all three technologies.

8. **One important thing: RabbitMQ has disadvantages too**

Don't introduce RabbitMQ just because you're using microservices.

It introduces additional complexity:

- You need to maintain RabbitMQ infrastructure.
- You need to monitor queues.
- You need to handle failed messages and dead-letter queues.
- You need to consider duplicate message processing.
- You need to design idempotent consumers.
- You need to handle eventual consistency.

Also, RabbitMQ acknowledgements and retries do not automatically guarantee exactly-once business processing. Your application must handle duplicates safely.

My recommendation: Start with HTTP for direct request/response communication. Introduce RabbitMQ when you have background processing, independent services, traffic spikes, or a real need for reliable asynchronous messaging.

---

# Understanding ClientsModule.register() in NestJS in chat-client.module.ts

```JS
//This code in your chat-client.module.ts is basically telling your bank-api:
//"Create a RabbitMQ connection so I can send messages to my chat-service microservice."
//This is the configuration that tells NestJS how to create and configure the RabbitMQ client that your ChatClientService injects.

ClientsModule.register([
  {
    name: CHAT_SERVICE,
    transport: Transport.RMQ,
    options: {
      urls: ['amqp://localhost:5672'],
      queue: 'chat_queue',
      queueOptions: {
        durable: true,
      },
    },
  },
]);
```

1. ClientsModule.register([...])

```JS
ClientsModule.register([
  {
    // configuration
  },
]);

//This tells NestJS:
//"Register a microservice communication client inside this module."
// NestJS creates a client based on the configuration you provide.
// Later, you can inject that client into another class, such as your ChatClientService.
// Without registering the client, NestJS wouldn't know how to create the ClientProxy that you inject. Without registering can't use ClientProxy
```

2. name: CHAT_SERVICE

```JS
name: CHAT_SERVICE,

//This is the name (injection token) that NestJS uses to identify this RabbitMQ client.


//For example, you might have a constant file:
// in chat-client.constants.ts
export const CHAT_SERVICE = 'CHAT_SERVICE';


//Then in your ChatClientService:
constructor(
  @Inject(CHAT_SERVICE)
  private readonly client: ClientProxy,
) {}


//NestJS sees:
@Inject(CHAT_SERVICE)

// And says:
// "Find the RabbitMQ client registered under the name CHAT_SERVICE and inject it here."

-------------------------

//in chat-client.module.ts
Registers client under CHAT_SERVICE
     ↓
//ChatClientService
@Inject(CHAT_SERVICE)
//Receives the registered client


//This is dependency injection.
//You don't manually create the RabbitMQ client inside ChatClientService. NestJS provides it for you.
```

3. transport: Transport.RMQ

```JS
transport: Transport.RMQ,

// This tells NestJS:
// "Use RabbitMQ as the communication transport."

// NestJS supports different transports, such as RabbitMQ, TCP and others.
// You are selecting RabbitMQ.
```

4. urls: ['amqp://localhost:5672']

```JS
urls: ['amqp://localhost:5672'],

This tells your bank-api where RabbitMQ is located.

Part	        Meaning
amqp://     	RabbitMQ's messaging protocol (AMQP)
localhost	    RabbitMQ is expected to be accessible on the same machine
5672	        RabbitMQ's usual AMQP port

//Important: localhost means the machine or network environment where your bank-api is running.

//If bank-api and RabbitMQ are running in separate Docker containers, localhost usually won't work for connecting to the RabbitMQ container. You would typically use the RabbitMQ container's service name, such as rabbitmq, within the Docker network.
//For example:
// urls: ['amqp://rabbitmq:5672'],
```

5. queue: 'chat_queue'

```JS
queue: 'chat_queue',

//This tells your RabbitMQ client which queue to use.

//In simple words:
"When I communicate with the chat microservice, use the RabbitMQ queue named chat_queue."

//Your bank-api sends messages through this queue configuration.
//Your chat-service must also be configured to consume from the corresponding queue for this communication to work.

//For example, your chat-service might have:
// chat-service/src/main.ts

async function bootstrap() {
  const app = await NestFactory.createMicroservice(
    AppModule,
    {
      transport: Transport.RMQ,
      options: {
        urls: ['amqp://localhost:5672'],
        queue: 'chat_queue',
        queueOptions: {
          durable: true,
        },
      },
    },
  );

  await app.listen();
}

bootstrap();

//Both sides need compatible RabbitMQ connection and queue configuration. (you add RabbitMQ connection separatelly in chat-client.module.ts and chat-service/src/main.ts)

//Your bank-api is the client sending requests. Your chat-service is the microservice listening for messages.
```

6. queueOptions: { durable: true }

```JS
queueOptions: {
  durable: true,
},

// This tells RabbitMQ:
// "Create or use a durable queue, so the queue itself survives a RabbitMQ restart."
// Durable means the queue definition survives a broker restart.

// For example:
// Imagine RabbitMQ is restarted.
// If the queue is durable, RabbitMQ can recreate that queue after restarting.
// But durable does not automatically mean every message is safe.

// To improve message reliability, you generally also need persistent messages, proper acknowledgements, retry handling and appropriate queue configuration.

Setting	                   Meaning

durable: true	            Queue survives a RabbitMQ restart
Persistent messages	      Messages are marked to survive broker restart, subject to RabbitMQ's storage and configuration
Acknowledgements	        Consumer confirms that it processed a message
Retry handling	          Failed messages can be retried appropriately
```

7. Putting the whole configuration together

Let's translate your entire code into ordinary English:

```JS
ClientsModule.register([    //<--1
  {
    name: CHAT_SERVICE,  //<--5
    transport: Transport.RMQ,  //<--2
    options: {
      urls: ['amqp://localhost:5672'], //<--3
      queue: 'chat_queue',  //<--4
      queueOptions: {
        durable: true,  //<--5
      },
    },
  },
]);

What you're telling NestJS
1. Register a client so my bank-api can communicate with another microservice.
2. Use RabbitMQ for that communication.
3. Connect to RabbitMQ at localhost:5672.
4. Use the queue named chat_queue.
5. Make the queue durable so the queue definition survives a RabbitMQ restart.
6. Register this client under the name CHAT_SERVICE, so I can inject it into my ChatClientService.
```

8. How everything connects

```JS
//bank-api
ClientsModule.register()
//Creates RabbitMQ client
     ↓
//Connects to
RabbitMQ
chat_queue
//Receives and routes messages
     ↓
//Consumed by
chat-service
//NestJS microservice listening to RabbitMQ
@MessagePattern('chat.get_history')
```

- The key distinction: ClientsModule.register() configures the RabbitMQ client in bank-api. (Register RabbitMQ in chat-client.module.ts file)
- The chat-service separately configures itself as a RabbitMQ consumer. (Register RabbitMQ in chat-service/src/main.ts file)
- The matching message pattern, such as chat.get_history, tells NestJS which handler should process the incoming request.

# 🧬 Overall microservice structure

1. You need to create separate/independent folder – for microservice project.

- Microservice - is its own Nest.js app. separate application (e.g. another NestJS app)

2. Then create Nest.js application –( BankChat-api) using HTTP calls, WebSockets (Nest.js supports this), Or libraries like:Socket.IO and Async communication (events) messengers (RabbitMQ, Apache Kafka)

Think of chat-service as: Its own mini-product or application With:

- its own API
- its own DataBase

```JS
Each microservice should have its own DB.

Example:

bank-api → PostgreSQL (accounts, transactions)
chat-service → MongoDB or PostgreSQL (messages)
👉 Never share the same DB between services.
```

- its own deployment pipeline (Independently deployable)

```JS
You should be able to:
- deploy chat-service without touching bank-api

it means:
-You can deploy chat-service without redeploying bank-api
-If chat crashes, banking still works
-You can scale chat independently (e.g., more instances)
// 👉 This is the real goal.
```

- its own scaling
- Loosely coupled to other services

```JS
A service can change, deploy, or even fail without breaking other services

✅ Tightly coupled - If changing your chat-service forces you to edit and redeploy bank-api, they are tightly coupled—even if they’re in different folders.

✅ Loose coupling - actually looks like-  Interaction only through contracts (APIs)

Your services should only know each other through well-defined interfaces, not internal code.


❌ Tight coupling
// bank-api imports chat-service code directly
import { ChatService } from '../chat-service';

✅ Loose coupling
POST /chat/message

- bank-api doesn’t know how chat works internally
- It only knows: “I send this request, I get this response”
- chat-service owns its DB
- Others must go through its API

You can change one service without breaking others


// For Example: you change ->
// message schema
// internal logic
// database type (Postgres → MongoDB)

✅ If loosely coupled:
    -No other service breaks

❌If tightly coupled:
    -Everything breaks 😄
    👉 If multiple services touch the same DB → they are tightly coupled.


Failure isolation: If chat-service goes down:
❌ Tight coupling
    · bank-api crashes or blocks

✅ Loose coupling
    · banking still works
    · chat features degrade gracefully



🔥 Concrete example (your project)

❌ Tightly coupled version (bad)
-bank-api:
    -writes directly to chat DB
    -imports chat models
-chat-service:
    -depends on bank DB
👉 This is basically one system split artificially.

✅ Loosely coupled version (good)
-bank-api:
    -handles users, auth
    -calls chat-service via API
-chat-service:
    -handles messages only
    -validates JWT
    -owns its DB
👉 Each service = independent unit



⚖️ Trade-offs (important)
Loose coupling is not “free”. You get your Pros and cons.

✅ You gain:
    · flexibility
    · scalability
    · independent deployment

❌ You lose:
    · simplicity
    · debugging ease
    · performance (network calls)
```

- Communicating over network (HTTP, messaging, etc.)

```JS
It exposes its own API (HTTP or otherwise)

Instead of direct HTTP calls:
    · bank-api emits event: UserCreated
    · chat-service listens and creates chat profile

Tools:
    · RabbitMQ
    · Apache Kafka

// “Uses HTTP methods” → not the full picture
// Your chat-service can expose REST endpoints like:
// POST /messages
// GET /conversations


// But for a chat system, HTTP alone is not enough.
// 👉 You’ll almost certainly need real-time communication via:
// WebSockets
// or libraries like Socket.IO
// Otherwise, users would need to constantly refresh to see new messages (bad UX).


connect microservices using HTTP
That’s fine to start, but microservices often evolve to:

HTTP (simple, synchronous)
or messaging via:
-RabbitMQ
-Apache Kafka

Example:
bank-api emits UserCreated
chat-service automatically creates chat profile
```

# Communication patterns

1. HTTP

```JS
//❌ this works but it is not the best option, When bankapp(Frontend - your Next.js) call api of your services
bankapp → calls bank-api
bankapp → calls chat-service


//✅ Better approach. When your Nest.js uses api of your services. This keeps frontend cleaner/simpler and centralizes logic, Easier to evolve later.
bankapp → bank-api
bank-api → chat-service

// Schema:
// Frontend(bankapp)
//    → bank-api (API Gateway)
//           → chat-service

    // API Gateway (optional but useful)
    //     -Instead of frontend calling multiple services:
    //     -Use an API gateway (could be your bank-api or a separate layer)


// API Gateway responsibilities
// Your bank-api should not just “forward requests”.

// It should handle:
// - Authentication (JWT issuing)
// - Authorization (who can message whom)
// - Request validation
// - Rate limiting (important for chat spam)
// - Aggregation (combine data from services)
// 👉 Think of it as the brain, not just a router.
```

# 🧩 High-level architecture

```JS
bankapp (Next.js frontend)
        ↓
bank-api (Nest.js - API Gateway / main backend) -> Bank database
        ↓
chat-service (Nest.js microservice)
        ↓
chat database

// bank-api = handles auth, users, accounts
// chat-service = handles messages, conversations, real-time
```

# 🚀 main.ts (HTTP + WebSocket)

```JS
async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.enableCors();

  await app.listen(3002); // chat-service runs separately
}
bootstrap();
```

```JS
💬 chat.controller.ts (REST)

@Controller('chat')
export class ChatController {
  constructor(private chatService: ChatService) {}

  @Get('conversations/:userId')
  getUserConversations(@Param('userId') userId: string) {
    return this.chatService.getConversations(userId);
  }

  @Post('message')
  sendMessage(@Body() dto: SendMessageDto) {
    return this.chatService.sendMessage(dto);
  }
}
```

```JS
// ⚡ chat.gateway.ts (real-time)

Uses Socket.IO under the hood (default in NestJS).

@WebSocketGateway({
  cors: true,
})
export class ChatGateway {
  @WebSocketServer()
  server: Server;

  handleConnection(client: Socket) {
    console.log('User connected:', client.id);
  }

  @SubscribeMessage('send_message')
  handleMessage(client: Socket, payload: any) {
    // broadcast to recipient
    this.server.to(payload.to).emit('receive_message', payload);
  }
}


// 🧠 chat.service.ts
@Injectable()
export class ChatService {
  async getConversations(userId: string) {
    // fetch from DB
  }

  async sendMessage(dto: SendMessageDto) {
    // save message to DB
    // optionally notify via gateway
  }
}
```

```JS
🔐 2. Auth between services

You don’t want chat-service to manage users.

Flow:

User logs in via bank-api
Gets JWT
Sends JWT to chat-service
chat-service verifies it
jwt.guard.ts

@Injectable()
export class JwtAuthGuard implements CanActivate {
  canActivate(context: ExecutionContext): boolean {
    const request = context.switchToHttp().getRequest();
    const token = request.headers.authorization;

    // verify JWT (same secret as bank-api)
    return true;
  }
}

🔗 3. bank-api → chat-service communication

Option A: HTTP (simple, recommended first)

Use NestJS HTTP module:

@Injectable()
export class ChatClient {
  constructor(private http: HttpService) {}

  async sendMessage(data: any) {
    return this.http.post('http://chat-service:3002/chat/message', data);
  }
}

Option B: Message queue (advanced)

Using:

RabbitMQ
Example idea:

client.emit('message_sent', payload);

chat-service listens:

@EventPattern('message_sent')
handleMessage(data: any) {
  // process async
}

🌐 4. Frontend (Next.js)

Real-time connection

import { io } from "socket.io-client";

const socket = io("http://localhost:3002");

socket.emit("send_message", {
  to: "user2",
  message: "Hello",
});

socket.on("receive_message", (msg) => {
  console.log(msg);
});

🚀 5. Docker (important for microservices)

Each service runs independently.

docker-compose.yml

version: '3.8'

services:
  bank-api:
    build: ./bank-api
    ports:
      - "3001:3001"

  chat-service:
    build: ./chat-service
    ports:
      - "3002:3002"

  chat-db:
    image: mongo
    ports:
      - "27017:27017"

🧠 Key takeaways (this is the real microservice part)

What makes this a true microservice:

✅ Separate Nest.js app
✅ Separate database
✅ Own API (REST + WebSocket)
✅ Independent deployment
✅ Communicates over network (HTTP or messaging)

⚠️ Common mistakes to avoid

❌ Sharing database between services
❌ Calling chat logic directly from bank-api code (tight coupling)
❌ No auth validation in chat-service
❌ Using only HTTP for chat (no real-time)


////////////////////////////////////////////////////////



🧩 Practical rules you can follow

If you remember nothing else, follow these:

No shared DB
No direct code imports between services
Communicate via HTTP or events
Design for failure (services can be down)
Each service owns one business domain
🧠 Simple mental model

Think of services like separate companies:

They don’t access each other’s databases
They don’t read each other’s code
They communicate via contracts (APIs/events)
One company failing doesn’t shut down the others
```

```JS
1. Service discovery / environment handling

Right now you’re hardcoding:

http://chat-service:3002

That works locally (Docker), but in real environments you’ll want:

environment-based URLs (process.env.CHAT_SERVICE_URL)
or service discovery (Kubernetes, Docker DNS, etc.)

👉 Otherwise deployments become painful.

2. API Gateway responsibilities (this is big)

Your bank-api should not just “forward requests”.

It should handle:

Authentication (JWT issuing)
Authorization (who can message whom)
Request validation
Rate limiting (important for chat spam)
Aggregation (combine data from services)

👉 Think of it as the brain, not just a router.

3. WebSocket auth (very commonly missed)

You mentioned JWT validation for HTTP — good.

But WebSockets ALSO need auth.

In your gateway:

handleConnection(client: Socket) {
  const token = client.handshake.auth.token;
  // validate JWT
}

👉 Otherwise anyone can connect and send messages.

4. User identity sync problem

Your chat-service “doesn’t manage users” — good.

But then:

👉 How does it know users exist?

You need one of these:

Option A (simplest)
chat-service trusts JWT only
extracts userId from token
does NOT store users locally
Option B (better for scale)
bank-api emits events:
UserCreated
UserDeleted
chat-service maintains its own lightweight user table

👉 This avoids calling bank-api constantly.

5. Message delivery guarantees (very important for chat)

Right now your design is:

send → save → emit via WebSocket

But what if:

user is offline?
socket disconnects?
service crashes mid-send?

You need:

persistence first (DB write before emit)
message status:
sent
delivered
read

👉 Otherwise messages can silently disappear.

6. Scaling WebSockets (this is where things break)

Single instance works fine.

Multiple instances → problem:

user connected to instance A
message handled by instance B

👉 message never reaches user

Solution:

Redis adapter for Socket.IO
or message broker (RabbitMQ / Kafka)

Example:

Socket.IO + Redis adapter

👉 This is mandatory if you scale horizontally.

7. Event-driven communication (you mentioned it, but it’s key)

You can start with HTTP:

bank-api → chat-service

But for real systems:

Use events for:

UserCreated
UserBlocked
TransactionCompleted → trigger notifications

👉 This decouples services even more.

8. Error handling & fallback strategy

You mentioned failure isolation — good.

Now make it real:

If chat-service is down:

bank-api should NOT crash
return:
partial response
or "chat unavailable"

Example:

try {
  await chatClient.sendMessage(...)
} catch (e) {
  // log only, don't break banking
}
9. Data modeling for chat (often underestimated)

Think early about:

conversations (1–1 vs group)
message pagination
indexing (very important for performance)
attachments (images/files)

👉 Chat grows fast — bad schema = pain later.

10. Security (critical for banking app)

You need more than basic JWT:

rate limiting (prevent spam / abuse)
message size limits
input sanitization (XSS)
audit logging (who sent what)

👉 Especially important in financial apps.

⚖️ One thing I’d push back on

“Never share the same DB between services”

That’s correct in principle, but:

👉 Early-stage projects sometimes overdo microservices.

If your app is still small:

microservices add complexity
debugging becomes harder
deployment overhead increases

Honest advice:

Your design is good
But only go full microservices if you actually need:
independent scaling
team separation
high traffic

Otherwise, a modular monolith can be enough.

🧠 Final refined architecture
Frontend (Next.js)
   ↓
bank-api (Nest.js - API Gateway)
   - auth
   - rate limiting
   - orchestration
   ↓
chat-service (Nest.js)
   - REST API
   - WebSocket gateway
   - message persistence
   - JWT validation
   ↓
chat DB

+ Redis (for WebSocket scaling)
+ (optional) RabbitMQ/Kafka (events)
🔥 Bottom line

You’re 90% there. The real upgrades you need:

WebSocket authentication
Redis adapter for scaling
Event-driven communication (not just HTTP)
Proper failure handling
Thoughtful message persistence design
```
