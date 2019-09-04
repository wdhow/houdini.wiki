### Repeat list items twice to populate an ordered menu with token-label pairs
With ordered menus you need to return a _flattened_ list of token/label menu item pairs. If your labels are going to be the same as your tokens, you can employ the following code:
```Python
import itertools

def make_pairs(l):
    return list(itertools.chain.from_iterable([itertools.repeat(x,2) for x in l]))
```
This code does the following data transform, which can be used inside a menu script:
```Python
>> make_pairs(['item1', 'item2', 'item3'])
['item1', 'item1', 'item2', 'item2', 'item3', 'item3']
```