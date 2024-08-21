# Overview
Conditions are the fundamental building block of filters. Every filter defines a set of conditions that your users can use to build up their perfect criteria.

Every condition is entirely encapsulated, supplies its own configuration options, its own [validation](https://github.com/clickfunnels2/refine-rails/wiki/Conditions#validating-user-input) logic, and its own method to [apply the user's data to the query](https://github.com/clickfunnels2/refine-rails/wiki/Conditions#querying).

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

* [Boolean](https://github.com/clickfunnels2/refine-rails/wiki/Condition-Types:-Boolean) - filter on boolean attributes.
* [Date](https://github.com/clickfunnels2/refine-rails/wiki/Condition-Types:-Date) - filter on date attributes.
* [Date with Time](https://github.com/clickfunnels2/refine-rails/wiki/Condition-Types:-Date-with-Time) - filter on attributes that have a date and time.
* [Numeric](https://github.com/clickfunnels2/refine-rails/wiki/Condition-Types:-Numeric) - filter on a numeric attribute.
* [Option](https://github.com/clickfunnels2/refine-rails/wiki/Condition-Types:-Option) - filter on an attribute given from a defined set of options.
* [Text](https://github.com/clickfunnels2/refine-rails/wiki/Condition-Types:-Text) - filter on a text attribute.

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

If you are [storing your filters](https://github.com/clickfunnels2/refine-rails/wiki/Application-Wide-Configuration-Options#stored-filter-scope), it is vitally important that your condition's ID never change. If the ID were to change in your code but not in your stored state, the stored data would no longer be able to be matched to the condition.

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

# Clauses
In addition to attributes, a basic building block of conditions is "clauses".

The clause is the part of the condition that links the attribute to the data. Let's break that down a bit.

If you have a condition that allows your users to filter based on employee name, then your end users will end up with filters that include criteria like:

* Name equals "Aaron"
* Name starts with "A"
* Name does not contain "test"
The pattern that you can see here is `[attribute] [clause] [value]`.

In the examples above, the `attribute` is "Name". The values are "Aaron", "A", and "test'. The clauses are the words that link the `attributes` to the `values`: "equals", "starts with", and "does not contain".

## Default Clauses
Every standard condition that uses clauses defines its own set of reasonable defaults for you to use without having to change anything. However, there may be certain conditions where you don't want particular clauses showing up. Refine has provided a number of methods to make that easier for you.

## Excluding Clauses
If you would like to exclude certain clauses, you can do so by calling the `without_clauses` method.
```
TextCondition.new('name')
  .without_clauses([
     TextCondition::CLAUSE_SET,
     TextCondition::CLAUSE_NOT_SET
  ])
```
This will prevent the clauses from being sent to the frontend and shown to your end users. This also prevents them from being valid choices on the backend.

_Note_ - if a new exclusion is added after a filter is already in use as a Stored Filter, it might be possible for the `Refine::InvalidFilterError` to be raised because the clause is no longer available. So it is recommended that you think about which clauses you want before implementing.

## Including Only Certain Clauses
Instead of excluding clauses, if you'd prefer to strictly include specific clauses, the `only_clauses method` is available to you.
```
TextCondition.new('name')
  .only_clauses([
     TextCondition::CLAUSE_SET,
     TextCondition::CLAUSE_NOT_SET
  ])
```

With the configuration above, your end users would only be able to choose between the two clauses we've explicitly allowed, the `Is Set` and `Is Not Set` clauses.

## Adding Clauses Back
If you've excluded clauses that you need to later re-add, you can do that with the `with_clauses` method.
```
name_condition = TextCondition.new('name')
  .without_clauses([
     TextCondition::CLAUSE_SET,
     TextCondition::CLAUSE_NOT_SET
  ])
 
# Later on....
 
name_condition.with_clauses([TextCondition::CLAUSE_SET])
```
You can chain `with_clauses`, `without_clauses`, and `only_clauses` in any order that you want, but whatever you call last takes the precedence.

## Constants
Every standard condition uses clauses, which are represented by class level constants to ease development. We keep the string representations of the clauses as compact as possible so that [TODO stabilized filters]() can be as small as possible.

Any time you need to use a clause, it's recommended that you use the constant:
```
# This is good...
TextCondition::new('name')
  .only_clauses([
      TextCondition::CLAUSE_SET,
      TextCondition::CLAUSE_NOT_SET
  ])
 
# This is bad...
TextCondition.new('name')
  .only_clauses([
      'st',
      'nst'
  ])
```

## Displays
communicate via, while the display value is the value you can show to your end users.

For example, for the clause `TextCondition::CLAUSE_STARTS_WITH` the id is `'sw'` and the display is `'Starts With'` by default.

In many cases, you may want to have different display values than the ones we've provided for you. You can use the `remap_clause_displays` method to accomplish that.
```
TextCondition.new('name')
  .remap_clause_displays({
    TextCondition::CLAUSE_STARTS_WITH: 'begins with',
    TextCondition::CLAUSE_CONTAINS: 'includes',
  })
```

# Validating User Input
In most cases, your frontend UI will be built based on data from the backend, but it's still important that we validate user input and present validation errors if necessary.

## Automatic Validation
There are several common cases where we handle validation automatically for you, without any extra work on your part.

## Clauses
Every condition that uses [Clauses](https://github.com/clickfunnels2/refine-rails/wiki/Conditions#clauses) will validate that the user has selected one of the clauses allowed by the developer.

## OptionCondition
The OptionCondition will validate that the user has chosen one of the allowed values.

## DateCondition
The DateCondition will automatically validate that the inputs passed to it are of the appropriate type. If two dates are required, it will ensure that two dates are present.

If your user chooses a relative clause, the DateCondition will validate that the first input is a number and the second input is a direction ("ago" or "from now").

# Querying
It may be obvious, but it's worth stating: the end goal of this package is to generate a database query that represents the user's intent. That being the case, at some point we will need to take the data that the user has entered on the frontend and use that to build up a query on the backend.

The Condition's `apply` method is where this finally happens.

The most fundamental concept that underpins the entire Refine Filter Builder is that each condition is responsible for binding itself to the query.

That means that we can let the TextCondition concern itself only with text. The TextCondition can worry about things like finding records where

* an attribute starts with `[foo]`
* an attribute ends with `[foo]`
* an attribute contains `[foo]` anywhere

while the DateCondition can worry about records where

* an attribute is between `[date 1]` and `[date 2]`
* an attribute is before `[date 1]`
* an attribute is after `[date 1]`

Every condition is entirely encapsulated, supplying its own method to add the user's data to the query.

To learn more, take a look at the `apply` method of any of the standard conditions.

# Extending Standard Conditions
No matter how configurable the standard conditions may be, there are still going to be times when you need to do something custom for your application.

See details of custom conditions and how to create your own [TODO Custom Condition Type]()

# With Meta

the `with_meta` method is a catch-all for extra values being sent into conditions that are not specifically provided by other behaviors. Below are some of the more common examples of this:

## Category

When defining your conditions, you can provide a category option which will automatically group your conditions by the defined category.

```
 TextCondition.new("email_address")
          .with_meta({category: "user-details"})
```

## Recommended

When defining conditions, you can supply the meta attribute to surface a copy of the condition in the condition select under the category "Recommended". This allows you to bubble up commonly used or other suggested conditions to the user for highlight. Note this is intended for filters with 10+ conditions.

```
 TextCondition.new("email_address")
          .with_meta({recommended: true})
```

# With Icon

Icons can be used within the condition selection in the inline UI by use of one of two helper methods

## with_icon_class

when defining your conditions, use `with_icon_class` to prepend the list item with an `<i class={icon_class}></i>` attribute. This is best for use with libraries such as FontAwesome with just use CSS classes to render. 

```
 TextCondition.new("email_address")
          .with_icon_class("fa fa-envelope")
```


## with_icon_template

Use this method instead of `with_icon_class` to have more fine-tuned control over the rendering. This allows you to pass in a custom template just for the prepended elements.

```
 TextCondition.new("email_address")
          .with_icon_template(template_path: "filters_icons/main", locals: {})
```

