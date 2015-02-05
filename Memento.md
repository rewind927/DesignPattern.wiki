### Intent:
Without violating encapsulation, capture and externalize an object's internal state so that the object can be restored to this state later.
###Structure:

![](http://sourcemaking.com/files/v2/content/patterns/Memento-2x.png)

#####The Memento design pattern defines three distinct roles:

1. **Originator** - the object that knows how to save itself.
2. **Caretaker** - the object that knows why and when the Originator needs to save and restore itself.
3. **Memento** - the lock box that is written and read by the Originator, and shepherded by the Caretaker.


### Example:
GameStartMain

### Reference:
http://en.wikipedia.org/wiki/Memento_pattern  
http://sourcemaking.com/design_patterns/memento