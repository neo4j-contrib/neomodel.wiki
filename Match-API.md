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
```

```python
jim.friends.match(since__gt=yesterday()).filter(age__gt=5)

jim.friends.match(since__lt=year()).car.match(..).filter(model="")
```

Issues:
- multi type relationships
- how to return multiple types of node