This is a quick guide to reduce duplication of effort resolving spec harness errors that appear multiple times. If you find and resolve an error that you do not see listed here, please add a quick description of the error and how you were able to resolve it.

## How to Use This Guide

1. Look through the Quick Formatting Guide and consider reformatting instance variables to these styles and see if it resolves errors. It likely will. 
2. Then, you can go through each spec harness error and check the Error Guide below to see if someone has already resolved this type of error.  

## Reminder

You may need to update your RSpec tests to fit with this format, since our tests use fake data so they don't currently always deal with the same types of input/output formatting. 

## Quick Formatting Guide

### IDs

The spec harness wants IDs to be formatted as Integers. You'll likely need to update any ID formatting in your class file instance variables to this format: 

```rb
  def initialize(transaction_details)
    @id = transaction_details[:id].to_i
  end
```

### Prices

The spec harness wants prices to be formatted as BigDecimal objects in DOLLARS (they will come in from the CSV in CENTS). You'll likely need to update price formatting in instance variables to this format:

```rb
    @unit_price = BigDecimal(details[:unit_price]) / 100
```

### Times

The spec harness wants times to be formatted as Time objects (they will come from the CSV as Strings AND/OR Time objects). You'll likely need to add methods to your classes to deal with both inputs:

```rb
  def initialize(details)
    @created_at = details[:created_at]
    @updated_at = details[:updated_at]
  end

  def created_at
    return @created_at if @created_at.instance_of?(Time)

    Time.parse(@created_at)
  end

  def updated_at
    return @updated_at if @updated_at.instance_of?(Time)

    Time.parse(@updated_at)
  end
```

## Error Guide

### `undefined method 'id' for nil:NilClass`

If you see an error that looks like this:

<img width="936" alt="Screen Shot 2021-04-18 at 5 09 41 PM" src="https://user-images.githubusercontent.com/26797256/115163917-205e6700-a069-11eb-8209-80868f4b261c.png">

You're missing a #to_i on the relevant instance variable. Adding that will fix MULTIPLE errors, so it's good to handle that first before you go looking for other issues. 

### `undefined method 'update_credit_card_number' for nil:NilClass'

If you see an error that looks like this: 

<img width="930" alt="Screen Shot 2021-04-18 at 5 19 11 PM" src="https://user-images.githubusercontent.com/26797256/115165402-fad25d00-a06a-11eb-8ba7-4697910257af.png">

You need to account for a nil input to your #update method. Here's the method that caused the error:

```rb
def update(id, attributes)
    transaction = find_by_id(id)
    transaction.update_credit_card_number(attributes[:credit_card_number])
    transaction.update_credit_card_exp_date(attributes[:credit_card_expiration_date])
    transaction.update_result(attributes[:result])
    transaction.update_time
  end
```

And here's how it was resolved:

```rb
def update(id, attributes)
    transaction = find_by_id(id)
    unless transaction.nil?
      transaction.update_credit_card_number(attributes[:credit_card_number])
      transaction.update_credit_card_exp_date(attributes[:credit_card_expiration_date])
      transaction.update_result(attributes[:result])
      transaction.update_time
    end 
  end
```

### `Failure/Error: expect(transaction.created_at).to eq Time.parse("2012-02-26 20:56:56 UTC")`

If you see an error that looks like this:

<img width="1020" alt="Screen Shot 2021-04-18 at 5 28 46 PM" src="https://user-images.githubusercontent.com/26797256/115165591-be533100-a06b-11eb-9edb-226a0d6c02dc.png">

You need to account for times that come in as Strings and convert them to Time objects. The spec harness also likes to send times in as Time objects, so you'll need to account for either type of input. To do that, remove the `created_at` and `updated_at` methods from your `attr_reader` and add these methods to your class:

```rb
def created_at
    return @created_at if @created_at.instance_of?(Time)

    Time.parse(@created_at)
  end

  def updated_at
    return @updated_at if @updated_at.instance_of?(Time)

    Time.parse(@updated_at)
  end
```

