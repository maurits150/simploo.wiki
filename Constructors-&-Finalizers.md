This page will guide you through constructors and finalizers in SIMPLOO.

### Background
When working with classes there is often the need to:
* initialize variables as soon as you instantiate a class
* cleanup variables as soon as an instance is no longer used

This is where constructors and finalizers come into play. As the names suggest; a constructor can be used to initialize resources and will be called every time you instantiate a class, and a finalizer can be used to free resources and will be called after your instance is no longer being used.

### Constructor
The constructor has to be named `__construct` and has to point to a function.

```lua
class "Account" {
	public {
		__construct = function(self)
			self.balance = math.random(0, 1000) -- Now every time we create a new Account it will have a random balance between 1 and 1000.
		end;
		
		getBalance = function(self)
			return self.balance
		end;
	};
	private {
		balance = 0;
	};
}

local account = Account.new()
print(account:getBalance()) -- 795 !!!
```

> The constructor, just like any other member will be influenced by access modifiers. This means that a private constructor cannot be called by anyone but the containing class, and that a protected constructor can only be called by the containing class or it's children.

### Finalizer
The finalizer has to be called `__finalize` and has to point to a function.

```lua
class "Account" {
	public {
		__construct = function(self)
			self.balance = math.random(0, 1000)
		end;
		
		__finalize = function(self)
			if self.balance > 0 then
				print("Good job, you just lost " .. self.balance .. " dollars!") -- Because we love witty remarks!
			end
		end;
		
		getBalance = function(self)
			return self.balance
		end;
	};
	private {
		balance = 0;
	};
}

local account = Account.new()
-- now eventually the print will show up in the console!
```

An important fact about finalizers is that they will not get called immediately after you stop using your class. Lua has a build-in mechanism called the _garbage collector_ which takes care of cleaning up unused variables. However, the garbage collector only runs _periodically and at unpredictable intervals_. This means that your class won't be finalized until the garbage collector decides it's time to run. Also keep in mind that there is no guarantee that __finalize will run when you terminate your Lua host program.

> In the case that you want to run the garbage collector quicker, and thus finalize unused instances quicker, you can call the `collectgarbage()` function. This function does nothing more but force the garbage collection to look for unused variables and free them. You can put this function in some kind of timer that runs a few times per second in order to speed up finalization, at the cost of a little performance.