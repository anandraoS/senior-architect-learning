# Day 1: Architecture Fundamentals and Architect Thinking

## Objective

Learn to approach software problems as an architect rather than immediately
jumping into implementation or technology selection.

## 90-Minute Session

### Part 1: Understand Architecture (30 minutes)

Software architecture defines the important structures of a system,
their responsibilities, relationships, constraints and quality attributes.

An architect must answer:

1. What problem are we solving?
2. Who are the users and stakeholders?
3. What are the functional requirements?
4. What are the non-functional requirements?
5. What constraints exist?
6. What are the major components?
7. How do components communicate?
8. What happens when components fail?
9. How will the system scale?
10. How will we operate and monitor it?

### Part 2: Understand the Request Lifecycle (30 minutes)

Typical request flow:

Client
  -> DNS
  -> Load Balancer
  -> API Gateway
  -> Application
  -> Authentication / Authorization
  -> Business Logic
  -> Cache or Database
  -> Response

Important questions:

- Where can latency occur?
- Where can requests fail?
- Where should timeouts be configured?
- What should be logged?
- Which operations require transactions?
- Which operations can be asynchronous?

### Part 3: Architecture Exercise (30 minutes)

Scenario:

An e-commerce platform has 10 customers trying to purchase the last
3 iPhones simultaneously.

Requirements:

- Customers can add products to carts.
- Only 3 successful purchases are allowed.
- Two customers must not reserve the same remaining unit.
- Failed payments must release reservations.
- Expired reservations must release inventory.
- The system must remain correct under concurrent requests.

Think through these questions:

1. Should adding an item to a cart reserve inventory?
2. At what point should inventory be reserved?
3. How do we prevent overselling?
4. How do we handle payment failure?
5. What happens if payment succeeds but the application crashes?
6. How would the design change with 100,000 concurrent customers?

### Initial Architecture Principle

A shopping cart is not an inventory reservation.

Inventory should be reserved through an atomic operation during checkout.

For example, a database operation can conditionally decrement available
inventory only when sufficient stock exists.

Never depend on an ordinary application-level check followed by an update
without concurrency protection.

### Deliverables

By the end of Day 1, produce:

- Requirements document
- High-level architecture diagram
- Request lifecycle diagram
- Initial architecture decision record
- Failure scenario list

### Interview Questions

1. What is software architecture?
2. What is the difference between architecture and design?
3. What are functional and non-functional requirements?
4. What is an architecture decision record?
5. How do you prevent inventory overselling?
6. Why should architects consider failure scenarios?
7. Why is choosing microservices prematurely dangerous?

### Architect's Mindset

Do not begin with:
"Should we use Kafka, Redis or microservices?"

Begin with:
"What problem are we solving, what constraints exist, and what is the
simplest design that satisfies the requirements?"
