### MockData class

## Merchant and Item Mocks
```rb
require './data/mock_data'
require 'rspec'

# Get 10 items with 2 unique merchant ids by default
mock_items = MockData.items_as_hashes

puts "\ndefault length: #{mock_items.length}"
puts "first item: #{mock_items.first}"

# Get 10 merchants by default
mock_merchants = MockData.merchants_as_hashes

puts "\ndefault length: #{mock_merchants.length}"
puts "first merchant: #{mock_merchants.first}"

# Specify how many mocks you want
mock_items = MockData.items_as_hashes(number_of_hashes: 2)

puts "\nspecified length: #{mock_items.length}"
puts "first item: #{mock_items.first}"
puts "second item: #{mock_items[1]}"

# Specify the merchant id for each
mock_items = MockData.items_as_hashes(number_of_hashes: 20, merchant_id_range: (1..1))

puts "\nItems with only 1 merchant"
puts "first item merchant_id of 20: #{mock_items.first[:merchant_id]}"
puts "last item merchant_id of 20: #{mock_items.last[:merchant_id]}"

# this distributes each item evenly across each of the 4 merchants
mock_items = MockData.items_as_hashes(number_of_hashes: 20, merchant_id_range: (1..1))

puts "\nItems with only 4 merchants"
puts "first item merchant_id of 20: #{mock_items.first[:merchant_id]}"
puts "fifth item merchant_id of 20: #{mock_items[5][:merchant_id]}"
puts "last item merchant_id of 20: #{mock_items.last[:merchant_id]}"

# Modify how the dates are generated for updated_at and created_at
# Each mocked data item will follow this pattern where the created_at
# date will differ by 1 month from updated_at
custom_created_at = Proc.new { |date| date.prev_month }
mock_merchants = MockData.merchants_as_hashes(created_at: custom_created_at)

# Modify how the dates are generated for updated_at and created_at with no difference
custom_created_at = Proc.new { |date| date }
mock_merchants = MockData.merchants_as_hashes(created_at: custom_created_at)

# OR can be done like this, just less clean looking
mock_merchants = MockData.merchants_as_hashes(created_at: Proc.new do |date|
  date
end)

# ... With no difference or randomness (Proc methods can be passed like this as well 😉 )
mock_merchants = MockData.merchants_as_hashes(random_dates: false, created_at: Proc.new { |date| date})

class TestClassA
  # Dummy class
end

describe TestClassA do
  it 'allows us to mock stuff' do
    # Default behavior of generating 10 mocks
    item_mocks = MockData.items_as_mocks(self) # Generate actual mocks
    item_mock = item_mocks.first
    expect(item_mock.name).to eq 'Item 0'
    expect(item_mock.description).to eq 'Item Description'
  end
  it 'allows us to mock stuff' do
    items_data = MockData.items_as_hashes # Configure raw data with this method
    item_mocks = MockData.items_as_mocks(self, items_data) # Generate actual mocks
    item_mock = item_mocks.first
    expect(item_mock.name).to eq 'Item 0'
    expect(item_mock.description).to eq 'Item Description'
  end
end
```
## Invoice Mocks
```rb
# Get 10 invoices as hashes
invoice_hashes = MockData.invoices_as_hashes

# Get a selected number of hashes
invoice_hashes = MockData.invoices_as_hashes(number_of_hashes: 30)

# Get non-random status, all these hashes will have 'pending' as a status
invoice_hashes = MockData.invoices_as_hashes(custom_status: 'pending')

# Get non-random dates all time stamps will still differ by 1 month
invoice_hashes = MockData.invoices_as_hashes(random_dates: false)

# Control the ids with the follow if randomness needs to be removed

# All merchant_ids will equal 1
invoice_hashes = MockData.invoices_as_hashes(merchant_id_range: (1..1))

# Control the ids with the follow if randomness needs to be removed
# merchant_ids will equal any number between 1 and 10
invoice_hashes = MockData.invoices_as_hashes(merchant_id_range: (1..10))

# All customer_ids will equal 1
invoice_hashes = MockData.invoices_as_hashes(customer_id_range: (1..1))

# All customer_ids AND merchant_ids will equal 1
invoice_hashes = MockData.invoices_as_hashes(merchant_id_range: (1..1))
invoice_hashes = MockData.invoices_as_hashes(customer_id_range: (1..1))

class TestClassB
  # Dummy class
end

RSpec.describe TestClassB do
  it 'allows us to mock invoices' do
    # get 10 invoice mocks
    invoice_mocks = MockData.invoices_as_mocks(self)

    invoice_mock = invoice_mocks.first
    expect(invoice_mock.id).to eq 0
  end
end
```

## Invoice Item mocks

```rb
# Optional named parameters for customizing data:
# number_of_hashes: - Default is 10
# random_dates: - Default is true
# quantity: - All invoice item quantities will be set to this value
# invoice_id_range: - Default is within (1..10)
# item_id_range: - Default is within (1..10)
# unit_price: - All invoice item unit prices will be set to this value

invoice_items_as_hashes = MockData.invoice_items_as_hashes(number_of_hashes: 2)
invoice_items_as_mocks = MockData.invoice_items_as_mocks(self, invoice_items_as_hashes)

class TestClassC
  # Dummy class
end

RSpec.describe TestClassC do
  it 'allows us to mock invoice items' do
    # get 10 invoice item mocks
    invoice_item_mocks = MockData.invoice_items_as_mocks(self)

    invoice_item_mock = invoice_item_mocks.first
    expect(invoice_item_mock.id).to eq 0
  end
end
```

## Make your own mock(s)
```rb
class TestClassD
  # Dummy class
end

RSpec.describe TestClassD do
  it 'allows us to mock invoice items' do
    # Make a custom mock(s) depends on how many hashes you have
    # it's highly recommended that each hash share the exact same keys as symbols
    data_hashes = [{id: 10, name: 'Dustin'}, {id: 10, name: 'Mike'}]
    mocks = MockData.mock_generator(self, 'MyMockClassName', data_hashes)

    mocks = mocks.first
    expect(mock.name).to eq 'Dustin'
  end
end
```