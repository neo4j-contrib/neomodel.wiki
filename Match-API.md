(Used to be called `traverse()`)

```python
class Address(StructuredNode):
   name = StringProperty()
   street = StringProperty()
   town = StringProperty()
   post_code = StringProperty()

class Car(StructuredNode):
   model = StringProperty(unique_index=True)
   

class User(StructuredNode):
   name = StringProperty(unique_index=True)
   age = IntegerProperty()
   friend = Relationship(Address, 'FRIEND', ZeroOrMore)
   address = Relationship(Address, 'ADDRESS', ZeroOrOne)
   car =  Relationship(Address, 'CAR', ZeroOrOne)
```
Matching by label from a class

```python
User.filter(age__lt=16, )
User.exclude(age__lt=16, )
```

```python
jim.friends.match(since__gt=yesterday()).filter(age__gt=5)
jim.friends.all()
jim.friends.match(since__lt=year()).car.match(..).filter(model="")
jim.friends.filter(....) # same as search() although thats now deprecated
jim.friends.filter(....) # same as search() but negated
jim.friends.get() # calls filter but

jim.friends.match() # returns NodeSet
jim.friends.filter() # returns NodeSet

# there is no match() method on a NodeSet so jim.friends.filter().match() won't work

```

Issues:
- multi type relationships - disable chaining on multi type relationships.
- how to return multiple types of node