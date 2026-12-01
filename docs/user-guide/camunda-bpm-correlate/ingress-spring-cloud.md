The Spring Cloud Ingress Adapter is a component responsible for receiving Spring Cloud messages (using configured binding like Kafka, AMQP or others) and 
convert them into message format used by the library.

The adapter declares Spring Boot, Spring Cloud Stream, and Spring Kafka as `provided`.
The consuming application must supply these dependencies at runtime, including the binder for its messaging platform.

### Message

Kafka Message is received and the Kafka headers are converted to message headers. 
