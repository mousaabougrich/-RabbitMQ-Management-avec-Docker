# RabbitMQ Management with Docker

## Project Overview

This project demonstrates RabbitMQ queue management using the RabbitMQ Management UI accessible through Docker. It shows how to monitor, visualize, and interact with message queues in real-time.

## Screenshots
![alt text](image.png)
### Screenshot 1: Queue Overview (2iteQueue)

![Queue Overview](./screenshots/1-queue-overview.png)

Shows the main queue statistics and metrics:

- **Queue Name**: 2iteQueue
- **Features**:
  - Type: Classic queue
  - Durable: Yes (messages persisted to disk)
- **Queue Status**: Idle (no active processing)
- **Consumers**: 0 (no active consumers)

#### Metrics (Last Minute):
- **Queued Messages**: 2 ready, 0 unacked
- **Message Rates**: All at 0.00/s
  - Publish rate: 0.00/s
  - Deliver (manual ack): 0.00/s
  - Deliver (auto ack): 0.00/s
  - Consumer ack: 0.00/s
  - Redelivered: 0.00/s

---

### Screenshot 2: Getting Messages from Queue

![Get Messages](./screenshots/2-get-messages.png)

Demonstrates retrieving a message from the 2iteQueue:

#### Message Retrieval Settings:
- **Ack Mode**: Nack message requeue true (rejected messages return to queue)
- **Encoding**: Auto string/base64

#### Message 1 Details:
- **Exchange**: 2iteExchange
- **Routing Key**: (empty)
- **Redelivered**: 0 (first delivery)
- **Delivery Mode**: 2 (persistent)
- **Payload**: `Hi i'm Mousaab from RabbitMQ WebUI`

#### Available Actions:
- Move messages to another queue
- Delete messages from queue

---

## RabbitMQ Management UI Features

This setup provides access to:

- **Connections**: Monitor active client connections
- **Channels**: View message channels
- **Exchanges**: Create and manage message exchanges
- **Queues and Streams**: Manage queue configuration and view messages
- **Admin**: User management and server settings

### Server Info:
- RabbitMQ Version: 3.12.9
- Erlang Version: 25.3.2.7
- Virtual Host: All
- User: guest

---

## Docker Setup

This project uses Docker to run RabbitMQ with the management plugin enabled:

```bash
# Pull RabbitMQ image with management plugin
docker pull rabbitmq:3.12.9-management

# Run RabbitMQ container
docker run -d \
  --name rabbitmq \
  -p 5672:5672 \
  -p 15672:15672 \
  rabbitmq:3.12.9-management
```

### Access Points:
- **RabbitMQ API**: `amqp://localhost:5672`
- **Management UI**: `http://localhost:15672`
- **Default Credentials**: guest / guest

---

## Key Concepts

### Queue Types
- **Classic Queue**: Traditional queue type with all RabbitMQ features
- **Durable Queue**: Messages survive server restarts

### Delivery Modes
- **Mode 2**: Persistent (messages written to disk)
- **Mode 1**: Non-persistent (messages stay in memory)

### Message Acknowledgment
- **Auto Ack**: Consumer acknowledges immediately (risky - message lost if consumer crashes)
- **Manual Ack**: Consumer explicitly acknowledges after processing
- **Nack Requeue**: Rejected messages return to the queue

---

## Usage

1. **View Queue Metrics**: Navigate to "Queues and Streams" tab to monitor queue activity
2. **Retrieve Messages**: Use "Get Message(s)" to inspect messages without consuming them
3. **Monitor Connections**: Check "Connections" tab to see active clients
4. **Manage Exchanges**: Set up message routing via exchanges

---

## Notes

- Messages shown in the UI are retrieved without removing them (destructive action when Nack is disabled)
- The queue currently has 2 ready messages waiting to be consumed
- No active consumers means messages are accumulating in the queue
