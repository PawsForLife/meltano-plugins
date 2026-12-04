# Good and bad tests

Worked examples of the rules in [`../SKILL.md`](../SKILL.md). Shown in TypeScript; the shapes carry to any language.

## Behaviour, not mechanism

```typescript
// GOOD: observable behaviour through the public interface
test("user can check out a valid cart", async () => {
  const payments = new RecordingPaymentClient();
  const result = await checkout(cartWith(product), payments);
  expect(result.status).toBe("confirmed");
  expect(payments.charges).toEqual([{ amount: 25, currency: "AUD" }]);
});

// BAD: asserts an internal call, breaks on any refactor
test("checkout calls paymentService.process", async () => {
  const mockPayment = jest.mock(paymentService);
  await checkout(cart, payment);
  expect(mockPayment.process).toHaveBeenCalledWith(cart.total);
});
```

The good test asserts the external action through a recording mock at the payment boundary; the bad one mocks an internal collaborator and counts calls.

## Through the interface, not a side channel

```typescript
// BAD: bypasses the interface to verify
test("createUser saves to database", async () => {
  await createUser({ name: "Alice" });
  const row = await db.query("SELECT * FROM users WHERE name = ?", ["Alice"]);
  expect(row).toBeDefined();
});

// GOOD: verifies through the interface
test("createUser makes the user retrievable", async () => {
  const user = await createUser({ name: "Alice" });
  expect((await getUser(user.id)).name).toBe("Alice");
});
```

## Independent expected values

```typescript
// BAD: recomputes the expected value the way the code does
test("calculateTotal sums line items", () => {
  const items = [{ price: 10 }, { price: 5 }];
  expect(calculateTotal(items)).toBe(items.reduce((s, i) => s + i.price, 0));
});

// GOOD: an independent, known literal
test("calculateTotal sums line items", () => {
  expect(calculateTotal([{ price: 10 }, { price: 5 }])).toBe(15);
});
```

## Whole output, not fragments

```typescript
// BAD: spot-checks a fragment; the rest of the output can be wrong
expect(renderReport(input)).toContain("Total: 15");

// GOOD: the whole rendered output against its stored expected file
expect(renderReport(loadInput("monthly_report"))).toEqual(loadExpected("monthly_report.md"));
```

## Injected, narrow boundary

```typescript
// GOOD: the caller passes the client in; one function per operation
function processPayment(order: Order, payments: PaymentClient) {
  return payments.charge(order.total);
}

// BAD: creates its own client, so a test cannot substitute it
function processPayment(order: Order) {
  return new StripeClient(process.env.STRIPE_KEY).charge(order.total);
}
```
