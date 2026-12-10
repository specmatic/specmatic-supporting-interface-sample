# Supporting Interfaces

This sample demonstrates contract testing an Order Service whose behaviour spans HTTP and asynchronous events.
Specmatic tests the Order Service through its OpenAPI contract and its supporting AsyncAPI interface,
while using the dependency i.e. payment service’s OpenAPI and AsyncAPI contracts to run mocks.

## How it works

The Order Service processes orders asynchronously. It acknowledges incoming requests immediately and uses a shared `Correlation-Id` to correlate HTTP requests and Kafka events throughout the order lifecycle.

```mermaid
sequenceDiagram
    participant C as Client
    participant O as Order Service
    participant K as Broker
    participant P as Payment Service

    C->>O: POST /orders
    O-->>C: 202 Accepted (Correlation-Id)

    Note over O: Look up product
    O->>P: POST /payment/initiate (Correlation-Id)
    P-->>O: 202 Accepted HTTP response

    Note over P: Process payment
    P->>K: Publish to payment-status channel
    K-->>O: Consume payment-status event

    Note over O: Update order status
    O->>K: Publish to order-status channel
    K-->>C: Consume order-status event
```

### Execution flow

1. **Create order:** The client sends a `POST /orders` request. The Order Service immediately returns a `202 Accepted` response with a `Correlation-Id`.
2. **Initiate payment:** The Order Service looks up the product and asynchronously calls `POST /payment/initiate`, propagating the same `Correlation-Id`.
3. **Process payment:** The Payment Service processes the payment and publishes an event to the payment status channel in Kafka.
4. **Update order:** The Order Service consumes the payment status event, identifies the corresponding order using the `Correlation-Id`, updates its status, and publishes an event to the order status channel.
5. **Observe order status:** The client observes the order status channel for an event matching the `Correlation-Id` received in the initial HTTP response.

## Run the contract tests

Use Docker with the Compose plugin and a Specmatic Enterprise license. Compose looks for the license
in `$HOME/.specmatic` by default. Set `SPECMATIC_LICENSE_DIR` if you keep it elsewhere.
Run from the repository root.

```shell
docker compose up --build --exit-code-from specmatic
```

Compose builds and starts the Order Service, waits for its health check, and returns the Specmatic
suite's exit code. Remove the containers and volumes after the run:

```shell
docker compose down -v --remove-orphans
```

To run the same suite through pytest with automatic cleanup, use Python 3.13 or later and
[uv](https://docs.astral.sh/uv/):

```shell
uv run pytest -s tests/contract
```

## HTML reports

After running the contract tests, open the generated reports:

- [OpenAPI contract test report](build/reports/specmatic/test/html/index.html)
- [OpenAPI mock report](build/reports/specmatic/stub/html/index.html)
