- [ ] Review each Iteration (We can probably break these out individually or as a group)

# Iteration 0 ( Estimated effort 8)

## Classes

- SalesEngine (1)
- MerchantRepository (1)
- Merchant (1)
- ItemRepository (3)
- Item (2) 

# Iteration 1 ( Estimated effort  5)

## Classes
More classes?

- SalesAnalyst

Our analysis will use the data to calculate information.

Who in the system will answer those questions? Assuming we have a sales_engine that’s an instance of SalesEngine let’s initialize a SalesAnalyst like this:

```rb
sales_analyst = sales_engine.analyst
```
## Questions that the analyst will answer:

### How many products do merchants sell? ( 2 )

### Which merchants sell the most items? ( 1 )

### What are prices like on our platform? ( 1 )

### Which are our Golden Items? ( 1 ) 

# Iteration 2 ( Estimated effort  5)

Classes:
- InvoiceRepository ( 3 )
- Invoice ( 2 )

## Questions iteration 2 to be answered: 

### How many invoices does the average merchant have? ( 1 ) 
### Who are our top performing merchants? ( 1 ) 
### Who are our lowest performing merchants? ( 1 ) 
### Which days of the week see the most sales? ( 1 ) 
### What percentage of invoices are not shipped? ( 1 )

# Iteration 3 ( Estimated effort  13)

Classes
- InvoiceItemRepository ( 3 ) 
- InvoiceItem ( 2 ) 
- TransactionRepository ( 3 ) 
- Transaction ( 1 ) 
- CustomerRepository ( 2 ) 
- Customer ( 1 ) 

Business Intelligence ( 1 )

# Iteration 4 ( Estimated effort  8)

Classes
- MerchantAnalytics ( 5 )

total_revenue_by_date
top_revenue_earners(optional arg) ( 1 ) 

merchants_with_pending_invoices ( 1 )

merchants_with_only_one_item
merchants_with_only_one_item_registered_in_month ( 2 ) 

revenue_by_merchant ( 1 )


Additional
- Blog Post ( 3 )

# Iteration 5 ( Estimated effort ?)

***********


### Break out the project using the Fibonacci scale
Fib scale rates the task based on an estimated amount of time it will take to complete
1 2 3 5 8 13 21 36 57

The project as a whole is estimated to take: 57 hours

Tasks rated above 3 or 5 should generally be broken down more

Example:
8 goes to 2 more tasks, 5 and 3
13 gets broken to 5 and 8 and 8 to 5 and 3 for a total of a (5) + (5) + (3) = 13 hours

## Workflow
Start at project total: ____ hours
For 6 iterations that breaks down to:

- Iteration 0 (8)
- Iteration 1 (5)
- Iteration 2 ( )
- Iteration 3 ( )
- Iteration 4 ( )
- Iteration 5 ( )

## Breaking down each Iteration
- Iteration 0 (Total 5)
  - 3, 2, and 1

