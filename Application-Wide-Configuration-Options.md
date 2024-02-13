The following is an overview of using the Refine initializer.
 
To use these features, you can define an initializer in your rails project as `config/initializers/refine_rails.rb`. Below is an example of one with every available option configured

```
Rails.application.config.to_prepare do
  Refine::Rails.configuration do |config|
    config.stored_filter_scope = ->(scope) do
      scope.where(workspace_id: Current.team&.id).where.not(name: nil).where.not(name: "")
    end

    # assign stored filters the current team ID on create
    config.custom_stored_filter_attributes = -> do
      {
        team_id: Current.team&.id
      }
    end

    # use custom stabilizer classes instead of the prebuilt ones
    config.stabilizer_classes = {
      db: Stabilizers::DatabaseStabilizer,
      url: Stabilizers::UrlEncodedStabilizer
    }

    # include all of the selected day in an "is on or before" and "is on or after" range
    config.date_lte_uses_eod = true
    config.date_gte_uses_bod = true

    # alphabetize option condition lists
    Refine::Rails.configuration.option_condition_ordering = ->(options) { options.sort_by { |o| o[:display].to_s.downcase } }
  end
end

```


### Stored Filter Scope
Allows the user to pre-specify a scope for stored filters.
```
config.stored_filter_scope = ->(scope) do
  scope.where(workspace_id: Current.workspace&.id).where.not(name: nil).where.not(name: "")
end
```


### Custom Stored Filter Attributes
Allows the user to store additional attributes onto stored filters. This assumes new columns have already been added to the table

```
config.custom_stored_filter_attributes = -> do
  {
    workspace_id: Current.workspace&.id
  }
end
```

### Stabilizer Classes
If you need to customize the behavior of the Stabilizers, here is how you would override them
```
config.stabilizer_classes = {
  db: Stabilizers::DatabaseStabilizer,
  url: Stabilizers::UrlEncodedStabilizer
}
```

### Date LTE/GTE inclusive
Use this to force the gem DateCondition to use beginning_of_day or end_of_day respectively when running the comparisons for the LTE or GTE clauses
```
config.date_lte_uses_eod = true
config.date_gte_uses_bod = true
```

### Change option condition ordering
Use this option to control how option conditions are displayed. For example, alphabetically
```
Refine::Rails.configuration.option_condition_ordering = ->(options) { options.sort_by { |o| o[:display].to_s.downcase } }
```