### Receiving Messages from RabbitMQ
The Batch service receives messages through the BatchRepositoryMessageService from other services in Hydra. There it is seen that multiple methods are attached to a specific RabbitMQ queue. Currently there are multiple queues used to separate what type of message is being read. This can vary from a single simpleBatch object to a list of Batch's.

### Sending Messages to RabbitMQ
Messages to other services are done in the BatchCompositionMessageService. Here a specified exchange and routing number are used to dictate what queue is to receive the message.
Currently services Batch sends messages to:
- Address
- Note
- Trainer
- Trainee