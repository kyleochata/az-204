# Azure Function

Azure Functions is a FaaS offering that allows devs to focus on writing code and not worry about maintaineing the underlying computing infrastructure.

## Components:

1. Function
- Represents code along with application runtime configuration

2. Function App
- Defines the underlying compute for a collection of functions.
- Defines the Hosting, Runtime, and other global configs

3. Input Bindings 
- One or more data sources that will be passed to the function when a trigger occurs.

4. Trigger
- The chosen event data that will cause the function to execute.
- **There can only be ONE trigger**

5. Output Bindings
- One or more data sinks that will receive outputted data from the function on successful execution.

![Faas-Components](./img/faasComp.png)

## Storage Considerations
Every function app requires a storage account to operate.
- If that account is deleted the functions will stop working.
Used for:
- Runtime operations: managing triggers, logging function executions, storing keys.
- Scaling: Consumption and Premium plans use storage to track instances and coordinate scaling
- Bindings & Triggers: Stroage svc like Blob, Queue, and Table are commonly used in function logic. 

**Blob-only & accts without Queue/Table are NOT supported. Must be general-purpos**

Types:
1. Blob Storage
- Maintain bindings state and function keys
- Default for Durable Functions task hubs
- Used for storing deployment packages: Flex Consumption plan

2. Azure Files
- File share used to store and run function app code in a Consumption Plan and Premium Plan.
- Azure Files is set by default
    - Can create an app without Az-Files under certain conditions
- Required for dynamic scaling on Windows-based plans

3. Queue Storage
- Used by task hubs and failure/retry handling in Durable Functions
- Queue triggers process messages as they are added

4. Table Storage
- Used by task hub state in Durable Functions
- I/O bindings for structured data.