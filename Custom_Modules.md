If you want to create a module which makes use of the contract definition, it needs to respond to the following interface:
```ruby
class CustomModule
  def self.go contract
    # This method will receive the contract from the test runner and is expected to return all generated reports
  end

  def self.order
    # Some modules need to be run first or last. If first, set this to 0. If last, set to 100. If you do not care, set it to any integer
  end
end
```