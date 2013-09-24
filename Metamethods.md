This page will guide you through metamethods in SIMPLOO. The only thing you need is a basic understanding of Lua and object oriented programming.

### Background
Metamethods are functions that can be used to manipulate the behavior of a given object, and are triggered based on events. Some examples of events that can trigger a metamethod are; the addition of two objects, the multiplication of two objects, any access attempt to an entry that's stored in an object, or simply when you want the string representation of an object.

In ordinary lua, you usually combine multiple metamethods into a single table called a metatable, which is then applied to the object which you want to manipulate. In simploo, you don't have to think about metatables. You can directly specify the metamethods that you want to hook into.

### Metamethods

You can mark one or more members as a metamethod using the `meta` modifier. The members that you mark have to be valid lua metamethods, or the member will go unused.

> The following metamethods are supported right now: __len, __unm, __add, __sub, __mul, __div, __mod, __pow, __concat, __eq, __lt, __le, __tostring, __index, __newindex

Let's first start with a trivial example where we modify the string representation of a class.
```lua
class "Cat" {
	public {
		setAge = function(self, newAge)
			self.age = newAge
		end;
	};
	
	private {
		age = 0;
	};
	
	meta {
		__tostring = function(self, originalRepresentation)
			if self.age < 1 then
				return "Cute Kitty"
			elseif self.age < 10 then
				return "Normal Cat"
			elseif self.age >= 10 then
				return "Old Cat"
			end
		end;
	};
}

local cat = Cat.new()
cat:setAge(0)
print(cat) -- Cute Kitty
cat:setAge(6)
print(cat) -- Normal Cat
cat:setAge(12)
print(cat) -- Old Cat
```


