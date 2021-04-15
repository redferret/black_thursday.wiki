### MockData class
```rb
require './data/mock_data'
require 'rspec'

# Get 10 items with 2 unique merchant ids by default
mock_items = MockData.items_as_hash

puts "\ndefault length: #{mock_items.length}"
puts "first item: #{mock_items.first}"

# Get 10 merchants by default
mock_merchants = MockData.merchants_as_hash

puts "\ndefault length: #{mock_merchants.length}"
puts "first merchant: #{mock_merchants.first}"

# Specify how many mocks you want
mock_items = MockData.items_as_hash(number_of_mocks: 2)

puts "\nspecified length: #{mock_items.length}"
puts "first item: #{mock_items.first}"
puts "second item: #{mock_items[1]}"

# Specify how many merchants for all generated items, 0 merchants is illegal (division by zero will happen)
mock_items = MockData.items_as_hash(number_of_mocks: 20, number_of_merchants: 1)

puts "\nItems with only 1 merchant"
puts "first item merchant_id of 20: #{mock_items.first[:merchant_id]}"
puts "last item merchant_id of 20: #{mock_items.last[:merchant_id]}"

# this distributes each item evenly across each of the 4 merchants
mock_items = MockData.items_as_hash(number_of_mocks: 20, number_of_merchants: 4)

puts "\nItems with only 4 merchants"
puts "first item merchant_id of 20: #{mock_items.first[:merchant_id]}"
puts "fifth item merchant_id of 20: #{mock_items[5][:merchant_id]}"
puts "last item merchant_id of 20: #{mock_items.last[:merchant_id]}"

# All mocked data can be returned without random dates but will still differ by 1 year
mock_merchants = MockData.merchants_as_hash(random_dates: false)
puts "\nfirst merchant created_at: #{mock_merchants.first[:created_at]}"
puts "first merchant updated_at: #{mock_merchants.first[:updated_at]}"
puts "\nlast merchant created_at: #{mock_merchants.last[:created_at]}"
puts "last merchant updated_at: #{mock_merchants.last[:updated_at]}"

# Modify how the dates are generated for updated_at and created_at
# Each mocked data item will follow this pattern of differing by 1 month
mock_merchants = MockData.merchants_as_hash do |date|
  # The time difference between created_at and updated_at for all data points
  date.prev_month
end

# Modify how the dates are generated for updated_at and created_at with no difference
mock_merchants = MockData.merchants_as_hash {|date| date}
# OR can be done like this, just less clean looking
mock_merchants = MockData.merchants_as_hash do |data|
  date
end

# ... With no difference or randomness
mock_merchants = MockData.merchants_as_hash(random_dates: false) {|date| date}

class TestClass
  # Dummy class
end

describe TestClass do
  it 'allows us to mock stuff' do
    items_data = MockData.items_as_hash # Configure raw data with this method
    item_mocks = MockData.items_as_mocks(items_data) { self } # Generate actual mocks
    item_mock = item_mocks.first
    expect(item_mock.name).to eq 'Item 0'
    expect(item_mock.description).to eq 'Item Description'
  end
end
```
