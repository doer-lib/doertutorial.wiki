# Episode 3: How to Read a Doer Diagram

[YouTube: How to Read a Doer Diagram](https://youtu.be/WQR9Y11LRJ4)

When you develop a backend system using the Doer library, on every buid, it generates `doer.dot` file, which you can render as a Doer Diagram. The diagram is easy to understand, but it’s not UML or other standard notation, so let me explain what the Doer diagram shows.

Do you remember how Doer methods are invoked?

```plantuml
@startuml Pay Order Sequence Diagram
participant DoerService as DS
database Postgres as PG
participant OrderDao as DAO
participant OrderProcessor as OP

note over DS : ""Select task with""\n""status = 'Goods reserved' for""\n""@AcceptStatus("Goods reserved")""\n""annotated metod""
DS -> DS : runTask
activate DS
group transaction [1]
    DS -> PG : in_progress = TRUE
    note over DAO : @DoerLoader
    DS -> DAO : loadOrderForTask(task)
end

note over OP : ""@AcceptStatus("Goods reserved")""
DS -> OP : ""payOrder(task, order)""
activate OP
    note right : ""Calling Doer Method.""\n""It does a business work and""\n""task.setStatus("Order paid")""
deactivate OP

group transaction [2]
    DS -> PG : in_progress = FALSE, \n status = 'Order paid'
    note over DAO : @DoerUnloader
    DS -> DAO : ""saveOrder(task, order)""
    DS -> PG : INSERT ... task_logs
end

deactivate DS
@enduml
```

<img width="761" height="714" alt="image" src="https://github.com/user-attachments/assets/e301e76c-bf29-48c5-97b0-f4bb2cc0cf5a" />

Let’s take this `payOrder` method as an example. It’s annotated with `@AcceptStatus("Goods reserved")`. So, the `DoerService` selects a task with the status `Goods reserved`, and in one transaction updates the `in_progress` column to `TRUE` and loads the order. And then the Doer method is invoked.

Once the method finishes, a second transaction updates the task once again: `in_progress` is set to `false`, and status is set to, whatever value was set inside the Doer method.

So here tasks combined state changes 2 times. Before the Doer method call - `in_progress` is updated to `TRUE` and after the Doer method is called `in_progress` to `FALSE` and `status` to the new value.

From the java source code, we can figure out every task status, every Doer method, and every possible task state transition. So let's do that and create UML state diagram.

```plantuml
@startuml Doer Diagram

hide empty description

'state "cancelPayment()" as x {
'   state B11
'   state B8 
'   state B5 
'}

'states with in_progress = FALSE
state A1  : ""New order created""
state A2  : ""Order processing started""
state A3  : ""Goods reserved""
state A4  : ""No Goods""
state A5  : ""Rejected No Goods""
state A6  : ""Order paid""
state A7  : ""Payment failed""
state A8  : ""Rejected No Payment""
state A9  : ""Order shipped""
state A10 : ""Order Not shipped""
state A11 : ""Rejected No Shipping""
state A12 : ""Payment cancelled""
state A13 : ""Reservation cancelled""
state A14 <<end>>
state A15 <<end>>

' states with in_progress = TRUE
state B1  #white : ""New order created""
state B2  #white : ""Order processing started""
state B3  #white : ""Goods reserved""
state B4  #white : ""No Goods""
state B5  #white : ""Rejected No Goods""
state B6  #white : ""Order paid""
state B7  #white : ""Payment failed""
state B8  #white : ""Rejected No Payment""
state B9  #white : ""Order shipped""
state B10 #white : ""Order Not shipped""
state B11 #white : ""Rejected No Shipping""
state B12 #white : ""Payment cancelled""
state B13 #white : ""Reservation cancelled""

A1 --> B1
A2 --> B2
A3 --> B3
A4 --> B4
A5 --> B5
A6 --> B6
A7 --> B7
A8 --> B8
A9 --> B9
A10 --> B10
A11 --> B11
A12 --> B12
A13 --> B13

'B3 -[#red,dotted]-> A3 : [exception]\n[within retry condition]\n[initializes failing_since]

' Doer methods called
B1  --> B1  : startOrderProcessing()
B2  --> B2  : reserveGoods()
B3  --> B3  : payOrder()
B4  --> B4  : reportNoGoodsForOrder()
B5  --> B5  : cancelPayment()
B6  --> B6  : shipOrder()
B7  --> B7  : reportNoPaymentForOrder()
B8  --> B8  : cancelPayment()
B9  --> B9  : finishOrderProcessing()
B10 --> B10 : reportOrderNotShipped()
B11 --> B11 : cancelPayment()
B12 --> B12 : cancelReservation()
B13 --> B13 : rejectOrder()

B1 --> A2
B2 --> A3
B2 -[#red]-> A4
B3 --> A6
B3 -[#red]-> A7
B4 --> A5
B5 --> A12
B5 -[#red]-> A12
B6 --> A9
B6 -[#red]-> A10
B7 --> A8
B8 --> A12
B8 -[#red]-> A12
B9 --> A14
B10 --> A11
B11 --> A12
B11 -[#red]-> A12
B12 --> A13
B12 -[#red]-> A13
B13 --> A15

@enduml
```

* This A1, A2 and so one states for every task status, assuming `in_progress` is `FALSE`
* Then B-states, the same, but assuming `in_progress` is `TRUE`

That's all the states.

Now transitions.

* This A-to-B transitions are setting `in_progress` `TRUE` before the Doer method is called
* This B self-transitions show what Doer method is called
* And this last B-to-A transitions, I made them based on this `task.setStatus()` calls and `@OnExceptions`'s `setStatus` parameters in the source code.

These are all the possible states and transitions defined in the our source code. Actually there’s one more possible state transition thats not is shown here. It happens when a Doer method throws an exception but the retry timeout hasn’t elapsed yet. This is needed to allows the Doer method to be retried.

<img width="909" height="1538" alt="image" src="https://github.com/user-attachments/assets/ce6e0f6a-8257-4a43-a4b2-ed1fdeec1bbb" />

This is complete, standard, UML state diagram that reflects the business operation implemented in the java code.

Now I’d like to simplify the diagram.

1. First, the task statuses don’t add additional information. They used to define state transitions, which we already see on the diagram. So I’ll replace the A-states with gray circles and remove the text from B-states.
2. Second, instead of showing self-transitions, I would just put the Doer method name as a label on the node.
3. And finally, I will just merge all nodes when the Doer library should call the same Doer methods.

Compare diagrams.

<img width="865" height="1476" alt="image" src="https://github.com/user-attachments/assets/52f88213-7ad8-46e5-b7f0-7775ecb5b1c5" />

<img width="549" height="1393" alt="image" src="https://github.com/user-attachments/assets/75d750ac-6101-4ba4-9655-82d479f54a50" />

The Doer Diagram is very similar to our state diagram, with a few additions:

1. Methods like `saveNewOrder` (which doesn’t have an `@AcceptStatus` annotation) are also added in the diagram because they update the `task.status`.
2. The `@AcceptStatus` annotation may have a `delay` parameter (see pull request). Which is also highlighted on the diagram.
3. Tooltips are added to show task status values and retry configurations when needed.

So, the Doer Diagram is essentially a UML state diagram of a row in the `tasks` table as it is persisted in the database. But the appearance is adjusted to reflect how the backend system is programmed to behave. As a result, the Doer Diagram shows what is actually implemented in the backend system and stays aligned with the mental model of the business operation.

I hope you found this information useful.

