# Stakeholder decisions (2026-11-12)

These decisions answer the questions that the problem statement left open.

## Access

- Access is by brand only.
- A Manager owns one or more brands. The CEO sees all data.
- The Manager-to-brand mapping can be a configuration file or an access table. The design team selects which one.
- Customers, orders and metrics use only the purchases of the brands in the scope of the Manager.

## PII

- `user_id` or a stable pseudonym is permitted.
- Do not show names, email addresses, street addresses, postal codes or exact coordinates.
- Block row-by-row lists filtered by attributes such as age, or give an aggregate.

## Tools

- uv is preferred to pip.
