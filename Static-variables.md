This page will guide you through statics in SIMPLOO. The only thing you need is a basic understanding of Lua and object oriented programming.

### Background

When you declare a variable as static it's value will be shared across all instances of a class, and will be available even if you don't instantiate your class.

### Example

Lets say you want to track the number of instances of your class. This can be done by defining a static variable `instanceCount`. In your constructor you add 1 to the counter, and in your finalizer you remove 1 from your counter. By defining a static function called getCount you can then request the number of instances from your class.

```lua
class "CountedClass" {
	public {
		__construct = function(self)
			self.m_iInstanceCount = self.m_iInstanceCount + 1
		end;
		
		__finalize = function(self)
			self.m_iInstanceCount = self.m_iInstanceCount - 1
		end;
		
		static {
			getCount = function(self)
				return self.m_iInstanceCount
			end;
		};
	};
	
	private {
		static {
			m_iInstanceCount = 0;
		};
	};
}

local tblInstances = {}
for i=1, 5 do
	tblInstances[i] = CountedClass.new()
end

print(CountedClass:getCount()) -- 5!
```