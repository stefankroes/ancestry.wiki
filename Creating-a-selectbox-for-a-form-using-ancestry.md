## Option 1: Adding a cache

Assuming we have a model `Category`

* Add a new string field: names_depth_cache
* Add a before_save to your ancestry model:

```ruby
    before_save :cache_ancestry
    def cache_ancestry
      self.names_depth_cache = path.map(&:name).join('/')
    end
```

* In the controller: 

```ruby 
    @categories = Category.order(:names_depth_cache).map { |c| ["-" * c.depth + c.name,c.id] }
```

* In the form:

```ruby
    <%= f.select :parent_id, @categories%>
```

## Option 2: Complicated ruby

* In the form:

```ruby
    <%= f.select :parent_id, @categories%>
```

* In the controller:
```ruby
    Category.all.each { |c| c.ancestry = c.ancestry.to_s + (c.ancestry != nil ? "/" : '') + c.id.to_s 
      }.sort {|x,y| x.ancestry <=> y.ancestry 
      }.map{ |c| ["-" * (c.depth - 1) + c.name,c.id] 
      }.unshift(["-- none --", nil])
```
