# Cancellation Check: did the bot really cancel the order?

Building AI course project

## Summary

An AI tool that checks what a support bot tells a customer about order cancellation. If the answer does not match the real order status, it sends the case to a human.

## Background

Many online shops use AI bots to answer customers. A bot can sound sure, even when the action did not happen. Cancellation is not one simple button: the right answer depends on where the customer bought and where the order is now.

Possible problems:

* the customer believes the order is cancelled, but it is shipped
* money is not returned in time
* the bot promises a cancellation that is not possible any more
* the support team spends more time to fix it

I work with customer support and automation, so this problem is important to me.

## How is it used?

Support team leads and agents use the tool every day.

1. A customer asks to cancel an order.
2. The bot answers.
3. The tool reads what the bot promised.
4. It checks the sales channel (own online store or marketplace) and the order stage.
5. If the promise does not match, it creates an alert for a human agent.

### Decision logic

| Order stage | What can happen | Alert if the bot says |
| ----------- | --------------- | --------------------- |
| Not sent to the warehouse | Cancellation is possible | "Cancelled", but the order is still active |
| Sent to the warehouse, not shipped | The warehouse must confirm | "Cancelled" before the confirmation |
| Shipped | Cancellation is usually not possible | "Cancelled" |
| Already cancelled | Refund is checked | "Refunded", but there is no refund |

Orders from a marketplace can have different cancellation rules. The tool uses the rules of the channel where the order was made.

### Example (invented)

> Customer: Please cancel my order.
> Bot: Done, your order is cancelled.
> Order stage: sent to the warehouse, no confirmation.
> Tool: Alert. The bot confirmed too early.

## Data sources and AI methods

Data:

* conversations without personal data
* sales channel and order status
* cancellation rules for each channel
* examples labelled by people

Methods:

* a large language model to understand the request and what the bot promised
* simple rules to compare the promise with the order stage

AI is used only to understand the text. The status check uses rules, because they are more reliable.

How to measure success:

* how many real problems the tool finds
* how many alerts are false
* how many problems are found before shipping

## Challenges

* The model can misunderstand unclear messages, for example "I don't need it anymore".
* The order status can update with a delay, so the tool may need to check again later.
* Marketplace rules can change.
* Customer data must be protected.
* The tool does not cancel orders. A human makes the final decision.

## What next?

First, test the idea on invented conversations. Later, add refunds, replacements and address changes, and more languages. To build it, I need help from a developer and more knowledge about machine learning.

## Acknowledgments

* The Building AI course by the University of Helsinki and MinnaLearn
* An AI assistant (Claude) helped me to write the draft in English
