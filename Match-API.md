(Used to be called `traverse()`)

Matching relationships:

```python
jim.match_friends() # all friends

jim.match_friends(since__gt=yesterday()) # rel property since is greater than yesterday
```

Filtering nodes returned in a match
```python
jim.match_friends().where(name="Suzan")

jim.match_friends(since__gt=yesterday()).where(age__gt=2) # where statement acts on matched node?
```
Must have or must not have a rel:

