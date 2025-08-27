# Serverless Architecture

Serverless Architecture generally descirbes fully managed cloud services.
- Classification of a cloud service being serverless is not a Boolean answer, but a scale on where a cloud service has a degree of serverless

## Serverless Characteristics:
Serverless service could have all or most of the following characteristics:
1. Highly elastic, scalable
- Highly durable, available
- Secure by default
2. Abstracts away the underlying infrastructure and are billed based on theexecution of business task.
3. Serverless can Scale-to-Zero
- When not in use the serverless resources cost nothing.
**Pay-for-Value** : Don't pay for idle servers

Analogy of serverless --> energy rating labels that allow consumers to compare the energy efficiency of a product.
- Some services are more serverless than others

# Function as a Service (FaaS)
Allows devs to focus on just writing pieces of code (functions).
- Event-driven integration trigger functions based on event data or to emit event data.
- Generally multiple funcitons are orchestrated together to create a serverless app.
- Functions only run when needed.

FaaS is not serverless on its own.
- Only serverless if its fully-managed and scales to zero

![FaaS](./img/faas.png)