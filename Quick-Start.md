# Quick Start Usage
## Installation

Add this line to your application's Gemfile:

```ruby
gem 'api-tester'
```

And then execute:

    $ bundle

Or install it yourself as:

    $ gem install api-tester

## Usage in Code

Warning: This gem is still in alpha stage. Use at own risk 
understanding the contract will change until the first 
stable release

Define your endpoints using
```ruby
endpoint = Endpoint.new "Some name which is currently unused"
```

Define methods on endpoints

```ruby
get_method = ApiGet.new "http://yourbase.com/api/method"
```
Note: Currently only GET and POST have been created, but 
you can make your own so long as it has `call` and `verb` methods 
which will execute the method given parameters

Define fields used by the method (both Request and Response)
```ruby
request = Request.new.add_field(Field.new "fieldName")
```
Note: Similar to methods, you can create your own fields. 
They need to repond to:
```ruby
field.has_subfields?
values_array = field.negative_boundary_values
```

Put them together and call go and off you go!
```ruby
request = Request.new.add_field(Field.new "fieldName")
expected_response = Response.new(200).add_field(Field.new "fieldName")
get_method = ApiGet.new "http://yourbase.com/api/method"
get_method.request = request
get_method.expected_response = expected_response
endpoint = Endpoint.new "Unused Name Sorry"
endpoint.add_method get_method
tester = ApiTester.new(endpoint).with_module(Format.new)
expect(tester.go).to be true

```

## Dependencies

If your API has some setup which needs to happen before or after each call for a particular endpoint, you can use the TestHelper interface:

```ruby
class InfoCreator < TestHelper
  def before
    puts "This code runs before every call"
  end

  def after
    puts "This code runs after every call"
  end
end

tester = ApiTester.new(endpoint)
tester.test_helper = InfoCreator.new
expect(tester.go).to be true
```  