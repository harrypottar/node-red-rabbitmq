

# source
This repo is a fork from [@breshinas/node-red-contrib-amqp](https://github.com/breshinas/node-red-contrib-amqp) 

The nodes are adapted to work with RabbitMQ and their newer Quorom type queues. You can set the additional queue options from the node configuration.

## Installation

Install via the Palette Manager or from within your node-red directory (typically `~/.node-red`) run:

```
npm i @mnn-o/node-red-rabbitmq
```

## Usage

Provides three nodes and an amqp broker config node.
Please see the `Node Help` section from within node-red for more info

### Queue Arguments

Both `amqp-in` and `amqp-in-manual-ack` nodes support custom queue arguments via the "Queue Arguments" field in the node configuration. This allows you to configure RabbitMQ queue features such as:

- **Dead Letter Exchanges**: Route rejected/expired messages to another exchange
  ```json
  {
    "x-dead-letter-exchange": "dlx.myapp",
    "x-dead-letter-routing-key": "error"
  }
  ```

- **Message TTL**: Set time-to-live for messages in the queue
  ```json
  {
    "x-message-ttl": 60000
  }
  ```

- **Queue Length Limit**: Set maximum queue length
  ```json
  {
    "x-max-length": 1000
  }
  ```

These arguments are merged with the queue type (`x-queue-type`) and passed to RabbitMQ when the queue is asserted. If the queue already exists, the arguments must match or you'll receive a `PRECONDITION_FAILED` error.

## Development

### Build the project

```
npm run build
```

### Run tests

```
npm test
```

Run coverage:

```
npm run test:cov
```

