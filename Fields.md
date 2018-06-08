Fields are used by the modules to define things such as default values, unsupported input, and name of the field. They are defined with at least a name, but can also have required and default_value.

Use a field by:
```ruby
require 'api-tester/definition/fields/field'
field = ApiTester::Field.new name: 'field_name',
    required: true, 
    default_value: "some value"
```

# Custom Fields
If you want to make your own, it has to respond to the following interface:

```ruby
class CustomField
  def is_required
    # is this field required in the request/response?
  end

  def is_not_required
    # see above
  end

  def has_subfields?
    # does this field contain other fields?
  end

  def fields
    # If it has subfields, return them. Else return []
  end

  def seen
    # Right now the fields themselves keep track of how often they are seen during the test run. This method is called by the response evaluator when it finds a field
  end

  def display_class
    # Displayed in documentation (not yet implemented)
  end
end
```