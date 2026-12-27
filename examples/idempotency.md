# Example: a payment that never charges twice

## The problem story

A user pressed Pay once. Money was cut twice.

The payment reached the server and the money was taken. But the "done" reply got stuck in the network. The app saw no reply, thought the payment failed, and retried by itself. The server treated the retry as a brand new payment and charged again.

The lesson: a timeout does not mean "failed". It often means "finished, but you did not hear about it". Retries are normal. Your server must recognise a retry of the same payment.

## The idea in one line

Give each payment one unique key. Reuse the same key on every retry. The server saves the key with the result, and answers retries with the saved result instead of charging again. This key is called an idempotency key.

## Step by step

### Step 1: Create the key before the first request (app side)

Create the key when the user starts one payment. Keep it with that payment attempt. If the request fails or times out, retry with the same key. Only a truly new payment gets a new key.

```dart
// Flutter example, simplified
final paymentKey = const Uuid().v4(); // created once for this payment

Future<void> pay() async {
  // Disable the button so a double tap cannot start two payments.
  setState(() => _paying = true);
  try {
    final result = await api.post(
      '/payments',
      headers: {'Idempotency-Key': paymentKey},
      body: {'amount': 500, 'currency': 'BDT', 'orderId': order.id},
    );
    showSuccess(result);
  } on TimeoutException {
    // Do not assume failure. Ask the server what happened.
    final status = await api.get('/payments/status?key=$paymentKey');
    showStatus(status);
  } finally {
    setState(() => _paying = false);
  }
}
```

### Step 2: Save the key and result on the server

The database needs a unique constraint on the key. That constraint is the real guard, because two retries can arrive at the same moment.

```sql
CREATE TABLE payments (
  id            BIGSERIAL PRIMARY KEY,
  idempotency_key TEXT NOT NULL UNIQUE,
  user_id       BIGINT NOT NULL,
  amount        INTEGER NOT NULL,
  currency      TEXT NOT NULL,
  status        TEXT NOT NULL,        -- pending, succeeded, failed
  result_json   JSONB,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Step 3: Handle a repeated key by returning the old result

```text
When a payment request arrives:
  1. Read the Idempotency-Key header. Reject the request if it is missing.
  2. Look up the key.
     - Found, status succeeded: return the saved result. Do not charge.
     - Found, status pending: return "processing". Do not charge.
     - Not found: continue.
  3. Insert a row with the key and status pending.
     If the insert fails on the unique constraint, another retry
     won the race. Go back to step 2 and return that row's result.
  4. Charge through the payment gateway, passing the same key
     if the gateway supports idempotency keys.
  5. Save the final status and result on the row.
  6. Return the result.
```

### Step 4: Use the gateway's own support

Most payment gateways accept an idempotency key. Search the gateway docs for the word "idempotency" and pass your key through. Then even the gateway will not charge twice for the same key.

### Step 5: Test the bad cases

- Send the same payment request twice with the same key. Money moves once, both replies match.
- Send two requests with the same key at the same moment. Only one charge happens.
- Kill the network after the server charges but before the reply. Retry with the same key. No second charge, and the app shows the true status.
- Start a new payment. It must get a new key, or it will wrongly return the old result.

## Where else this idea fits

Any action that must happen only once: placing an order, sending money, booking a seat, creating a record that must not duplicate, granting a reward. If a retry would cause harm, it needs a key.
