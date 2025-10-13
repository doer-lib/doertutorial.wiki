# The Core Concept Behind the Doer Annotation Processing Library

[YouTube: The Core Concept Behind the Doer Library](https://youtu.be/KIhQfMMAUf0)

Backend systems usually need to make a lot of calls to external services. Processing single business operation may require several calls. For example, to process a purchase order, the backend may need to call an inventory system, a payment provider, and a delivery service. And these calls should be made in the correct.

However, network communication is not 100% reliable. Sometimes there are connection errors, HTTP 500 responses, or a request simply times out in the middle of the process.

The backend must handle these situations properly. Otherwise, the business operation might be left in an inconsistent state.

On top of that, we rarely run just a single copy of the application. In production, we usually have multiple instances running in parallel, all sharing the same database. And they need to run side by side without collisions or data corruption.

One of established ways to build reliable backends is to use the database for coordination. The Doer library facilitates this by persisting each business operation as a row in a `tasks` table, which is updated as the operation progresses. Making progress remain durable, visible, and recoverable if an application crashes.

Each task has:

* an **in\_progress** flag to guarantee that only one application instance works on it at a time
* a **status** field that represents the current step in the business workflow
* and a **failing\_since** timestamp that records when errors began, allowing us to do controlled retries and clear handover to a failure handling or compensation flow, if necessary

So, I repeat. The Doer library uses the `tasks` table in the database to track progress of business operations performed by the backend. And usually the business data lives in the same database, and this makes this solution very reliable.

Of course, like everything in software desing, this approach comes with several trade-offs:

* First, the business operation must be split into smaller retriable steps
* Then each step requires a short transaction before execution to set `in_progress` flag to `true`
* and another transaction after execution to reset the flag and update `tasks.status`

In return, we get:

* Relatively simple setup — just the database and the application
* Transparency, since SQL can be used to query both the current state of business operations and their processing history
* And resilience: as long as the database is fine, unfinished business operations will continue on another application instance after restart

# Demo

I would like to show how this approach looks on the database level.

Here we have "doertutorial" a demo order processing application. Just one business operation. 5 steps in happy-path.
Including 3 REST calls. I will run its happy-path integration test and show what SQL statements were run on the database.

In this IDE we need to disable incremental annotation processing. (-Djps.track.ap.dependencies=false)

In Integration Test configuration we need to update configuration for postgres docker container, to log all the statements.
 
Then we run the test. It takes about 10 seconds to start docker containers.

Ok. We open this `pg-err.txt` file. I'll highlight transactions.
So we scroll down to this `INSERT INTO orders ...` statement, where order is created. Together with order the tasks row was created.

Before first step `tasks.in_progress` flag set to `true`, order loaded. And then after first step `tasks.in_progress` flag set to `false` and `status` updated to `Order processing started`.

Before next step, `true`, after the next step `in_progress` `false`, `Goods reserved`

`True`, `false`, `Order paid`.

Then `Order shipped`.

And then, after the last step, `tasks.in_progress` flag set to `false`, and `status` set to `NULL` indicating that the business operation is finished.


As you can see this one business operation of 3 REST calls was split into 5 steps which became 10 short transactions in the database. At the same time all this updates make clear history of business operation's processing. And make our system always prepared for recovery.

With the simple idea of using the database for coordination, the Doer library helps build backend systems 
that stay consistent and transparent, work well in clustered deployments, and recover gracefully.
