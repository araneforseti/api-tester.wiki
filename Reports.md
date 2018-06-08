# Default

Currently reports are printed straight to standard out. 

# Custom Reporter

If you want to do something else, you can make your own reporter. Reports are stored by the tester and response to ```print```

The custom reporter will need to follow the following interface:
```ruby
class Reporter
  def add_new_report report
    # Adds a new report to be printed at conclusion of run
  end

  def add_reports reports
    # Adds a collection of reports to be printed at conclusion of run
  end

  def print
    # Method called when run is complete in order to print
  end
end
```
