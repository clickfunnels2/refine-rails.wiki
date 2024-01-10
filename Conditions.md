# Overview
Conditions are the fundamental building block of filters. Every filter defines a set of conditions that your users can use to build up their perfect criteria.

Every condition is entirely encapsulated, supplies its own configuration options, its own [TODO: validation]() logic, and its own method to [TODO: apply the user's data to the query]().

Imagine you wanted build a filter for Employee records that let your users filter on the employee's name, birthday, and start year. In that case, you would make an Employee filter, with conditions for name, birthday and start year.

We can build this hypothetical filter pretty easily:
```
class EmployeeFilter < Refine::Filter
  def table
    Employee.arel_table
  end
 
  def initial_query
    Employee.all
  end
 
  def conditions
    [
      TextCondition.new('name'),
      NumericCondition.new('start_year'),
      DateCondition.new('birthday'),
    ]
  end
end
```

With just a few lines of code in this tiny class, you've given your users the power to build totally custom queries that perfectly suite their needs. If HR needed a report of "Employees that started this year and have a birthday in the next 30 days", they could build it themselves without ever reaching out to a developer!

For your convenience, we provide a number of common conditions out of the box:

* [TODO Boolean]() - filter on boolean attributes.
* [TODO Date]() - filter on date attributes.
* [TODO Date with Time]() - filter on attributes that have a date and time.
* [TODO Numeric]() - filter on a numeric attribute.
* [TODO Option]() - filter on an attribute given from a defined set of options.
* [TODO Text]() - filter on a text attribute.

## Defining a Filter's Conditions
Every Filter class must implement a `conditions` method which returns the array of available conditions. You are welcome to build that array in any way you want, but usually it makes sense to just return an array, as in our example above.

Each condition in the array must extend the `Refine::Conditions` class.

### IDs
The first argument passed to the `new` method is always the `ID` of the condition. The `ID` is the unique identifier of an individual condition; **it should never change**. The ID is how the frontend and backend and know that they're talking about the same thing. Each ID needs to be unique per filter.

In the following bit of code, we're making a `TextCondition` that has an `ID` of `name`.
```
TextCondition.new('name')
```

In this example the backend is telling the frontend: "hey, there is a text condition called 'name' that you can use." The frontend then says: "ok, for that condition called 'name'... here is the data the user entered." Everything is linked together via ID.

The ID of the condition does not have to match your database column name, but often times it does. The ID of the condition is totally up to you and is not linked to the rest of your application in any way at all.

### Pretty Display / Label
In addition to an ID, every condition has a "Label" (or "Display") that's a prettier, human-readable label to be used on the frontend.

By default, we'll take the `id` that you pass in and try to "prettify" it for the end user. We call `humanize(keep_id_suffix:true)` and `titleize` on it. If you don't like this default, you're welcome to pass in a second parameter:
```
TextCondition.new('name', 'Employee Name')
```

In this example, had we not passed in a second parameter the user would be presented with a condition of "Name". This is probably fine, but in our example we've decided that "Employee Name" is more clear, so we override the default.

The chainable `with_display` method is available to you as well:

```
TextCondition.new('name').with_display('Employee Name')
```

## Extending Standard Conditions
Most of the time it's easiest to extend a standard condition instead of creating a new one from scratch. We have a whole section on [TODO extending standard conditions]() that covers that in more detail.

# Attributes
Almost all of the standard conditions are applied against attributes, which are usually columns in your database.

All of the conditions that operate on attributes use a `uses_attributes` module, which exposes a `with_attribute` method that you can use to set the attribute's value to either a column name or a raw expression.

## Setting An Attribute
By default, when you construct a condition that uses attributes, the `attribute` is optimistically set to the same value as the `id`.

For example, this:
```
DateCondition.new('published_at')
```
is exactly the same as:
```
DateCondition.new('published_at').with_attribute('published_at')
```

If you are [TODO storing your filters](), it is vitally important that your condition's ID never change. If the ID were to change in your code but not in your stored state, the stored data would no longer be able to be matched to the condition.

For clarity, you may decide to always explicitly set the attribute using the attribute method, even when the ID and attribute match. That is a perfectly reasonable decision!

## Relationship Attributes
There may be times when you want to allow your users to query attributes on related models, instead of the model upon which the filter is based.

We take of this common scenario for you. Normally when you set an attribute, it's understood to be an attribute on the base model. But if you pass and attribute in the form of `{relation}.{attribute}` then we'll handle the subquery required to query the relationship.

In the scenario where your filter is an `EmployeesFilter` filter, and there is a `Manager` relationship, you can easily allow your users to query on the manager's name by setting your condition up as follows:
```
TextCondition::new('manager_name').with_attribute('manager.name')
```
Every type of Rails relationship is supported and any condition that uses attributes supports querying attributes on related models. Infinitely nested relationships are also supported, although you'll need to weigh the performance considerations of multiple levels of nesting.

The following is valid:
```
TextCondition.new('regional_manager_name').with_attribute('manager.manager.name')
```