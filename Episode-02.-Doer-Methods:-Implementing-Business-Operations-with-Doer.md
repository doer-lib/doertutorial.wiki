# Episode 02. Doer Methods: Implementing Business Operations with Doer

[YouTube: Doer Methods: Implementing Business Operations with Doer](https://youtu.be/ZogcLGbe-0Q)

In the previous video, I explained how the Doer library tracks the progress of business operations using the tasks table.

In this video, I would like to show a complete example — how to model a business operation, split it into retriable steps, and implement each one.

I will use the Order Processing example from the doertutorial.

Here’s a pseudo-code to show how the orders should be processed.

```java

void happyPath(Order order) {
    order.setStatus(OrderStatus.PROCESSING);
    Reservation reservation = warehouse.reserveGoods(order);
    order.setReservationToken(reservation.token());
    Check check = bank.processPayment(order);
    order.setPaymentTransactionId(check.transactionId());
    TrackId trackId = warehouse.shipTheOrder(order);
    order.setDeliveryTrackingId(trackId.token());
    Log.infof("Order shipped %s", order.getId());
    order.setStatus(OrderStatus.SHIPPED);
}

void compensationPath(Order order) {
    // one of 3
    order.setRejectReason("Cannot reserve goods for this order.");
    order.setRejectReason("Payment not processed.");
    order.setRejectReason("Unable to ship the order.");
    if (order.getPaymentTransactionId() != null) {
        Check check = new Check(order.getPaymentTransactionId());
        bank.cancelPayment(check);
    }
    if (order.getReservationToken() != null) {
        Reservation reservation = new Reservation(order.getReservationToken());
        warehouse.cancelReservation(reservation);
    }
    order.setStatus(OrderStatus.REJECTED);
}

```

In the happy path order status set to PROCESSING, then goods reserved, payment processed, order shipped and order status set to SHIPPED.

In the compensation path, one of rejection reasons is set, depends what exactly failed in happyPath. Then payment cancelled, if needed; reservation cancelled if needed and order status set to REJECTED.

Backend systems can’t use this code as it is, because some of the calls are made over the network and may fail. In such cases, the backend should wait for a certain amount of time and retry the call.

However, it can’t simply use `Thread.sleep()` or similar blocking methods — the system needs to be able to stop and restart instances at any time, for example, during load balancing or when deploying updates.
After a restart, the business operation should continue exactly where it left off.

That's why we need to split the code into retriable steps.

Then the Doer library can run and track it reliable way.

Lets split the code.

For example, `processPayment` is a REST call that might fail temporarily. In that case, we may need to retry it — but there’s no reason to repeat everything that was successfully done before.

That’s why we should start a new step right before this call.

It’s also good to define step boundaries at the points where we need to commit the progress of the business operation or flush changes to the business data.

Steps should be defined as independent annotated methods. For example, we can define the `payOrder` step like this:

```java
@AcceptStatus("Goods reserved")
@OnException(retry = "every 5m during 30m", setStatus = "Payment failed")
public void payOrder(Task task, Order order) {

   Check check = bank.processPayment(order);
   order.setPaymentTransactionId(check.transactionId());

   task.setStatus("Order paid");
}
```

Inside the method body, we put the business logic and one additional line — updating the task status.
The `task.status` is used to track progress, so every step should update it.

The `@AcceptStatus` annotation tells Doer which task.status should be to call this method.
The `@OnException` annotation defines how often and how long to retry this method if it throws an exception. And, if it continues throwing exception, what `task.status` to set in order to handle failure.

Doer methods can declare any exceptions and accept an arbitrary set of parameters.
Based on parameters type Task is provided automatically. For other parameter types, we need to define `@DoerLoader` and `@DoerUnloader` methods.

```java
@DoerLoader
public Order loadOrderForTask(Task task) throws SQLException {
    return findOrderByTaskId(task.getId());
}

@DoerUnloader
public void saveOrder(Task task, Order order) throws SQLException {
    updateOrder(order);
}
```

The number of “decorations” needed to define a step may seem high, but the overall complexity stays low:
@AcceptStatus, setStatus, @OnException (if needed), and the method declaration.

Let me show what I mean.

**Demo**

This approach to defining steps is convenient for handling the details. The steps are isolated and focused, and this approach is also unit-test friendly. Any IDE can show where the method is called from in your tests.

But there’s another type of questions. For example: “Can the `cancelPayment` step be reached by a business operation without a previous attempt to process payment?”

To answer this, we can review all the task statuses and steps in the code that come before this step.

But its tedious and not very convenient.

**Demo**

To help answer these kinds of questions, the Doer library generates a `doer.dot` file, which you can render as a diagram.

```ssh
dot -Tsvg < target/classes/com/doer/generated/doer.dot > doer.svg
```

It provides a visual representation of all the business operations implemented in your backend system and is generated on every build.

For example looking at this diagram the question "Can `cancelPayment` be reached without `processPayment`?", we can instantly anwer: "Yes, when `reserveGoods` fails".

Lets summarize:

* Split the business operation into retriable steps
* Put each step in its own method
* Update `task.setStatus()` as well
* Use `@AcceptStatus` to define when the method should run
* Optionally, add `@OnException` to define retry/fallback behavior
* Compile and generate doer diagram to get an overview of all implemented operations

That's it. Have a nice day!
