# What is Flat Query?
The system we call Flat Query is a way to tell refine to build the query using simple joins and avoiding sub-selects for relational model lookups. This is not meant to be a replacement for the sub-select behavior that works in nearly all use cases, but a more specific optimization to help give you controls to avoid slow queries.

# How does it work?
Flat Query works at the filter object level, so you can either have the entire query be processed via flat query or the whole query processed via sub-select. There is not currently a way to mix and match on a per-condition basis. Instead, you should leverage the behavior exposed in the `Refine::Inspector` object to tell Refine how to build your query. Any queries on filter classes that include the `FlatQueryTools` module and return `true` from the method `can_use_flat_query?` will use flat_query. 

# Should I use Flat Query?
It's usually not going to be necessary to use this unless you're querying against large tables that need additional scoping or you need to use straight joins for a specific condition or use case that you are aware of in the code. **You should not attempt to use flat query in all use cases**

# Setup
To use Flat Query is pretty straightforward and is only 1 required step. Simply include the `FlatQueryTools` module in your filter

```
Class MyFilter < Refine::Filter
  include Refine::FlatQueryTools
end
```

At this point, for simple filters it will automatically begin using flat_query.

# Customizing `can_use_flat_query?`
By default, the `can_use_flat_query?` returns true if none of the following are on the blueprint
1. Or conjunction
2. Negative clauses like "Not in", "Not one of", and "Not Set"
3. Duplicate condition ids

It is strongly recommended to leave this default behavior in place because these cases are not supported by the flat_query behavior

In order to customize, you override `can_use_flat_query?` in your filter class. Below are a few examples

Lets say you have a particular condition in your filter that you know needs to be processed via sub-select no matter what:
```
def can_use_flat_query?
  super && !uses_condition("my-sub-select-condition")
end
```

You are free to add whatever you want to this to further fine-tune the situations which refine should use flat query or not.
