# 03 – Data Relationships  (first try: 50% – review)

## Keys
- Entity needs an **Identifier** (Id) to take part in relationships. Id = PK.
- **Only simple primary keys – NO composite keys.**
- **Reference attribute** = attribute of type *Entity Identifier* (e.g. `Order.CustomerId : Customer Identifier`) → DB foreign key.
- Can be mandatory or not. Default value `NullIdentifier()`.
- Static Entities can reference only Static Entities.

## Delete Rule (property of the **reference attribute**, applies when deleting record in the *referenced* entity)
| Rule | Effect (delete a Customer that has Orders) |
|---|---|
| **Protect** | Delete **not allowed** |
| **Delete** | Customer **and** all its Orders deleted (cascade) |
| **Ignore** | Customer deleted, Orders kept; **no referential integrity** (dangling refs) |

## Relationship types
| Type | Pattern | Entity pattern |
|---|---|---|
| 1-to-many | Customer → Orders | **Master-Detail**: Detail holds reference attr to Master (`Order.RequestedBy`). An entity may have several reference attrs. |
| 1-to-1 | Order ↔ Receipt | **Extension entity**: OrderReceipt's **Id is of type Order Identifier**, IsMandatory=Yes, Id **must be explicitly assigned** the Order Id on create. Shares identifier with base. |
| many-to-many | Orders ↔ Products | **Junction entity** (OrderProduct): own Id + one reference attr per entity (OrderId, ProductId). Unique index on both refs is useful. |

- Extension entity: could be merged, split for performance or if base entity is read-only.
- Junction entity can hold extra attributes (e.g. Quantity).

## Indexes
- Create to speed up queries; unique index prevents duplicates.
