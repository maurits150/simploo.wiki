This page will guide you through constructors and finalizers in SIMPLOO.

### Background
When working with classes there is often the need to:
* initialize variables as soon as you instantiate a class
* cleanup variables as soon as an instance is no longer used

This is where constructors and finalizers come into play. As the names suggest; a constructor can be used to initialize resources and will be called every time you instantiate a class, and a finalizer can be used to free resources and will be called after your instance is no longer being used.

### Constructor
The constructor has to be named `__construct` and has to point to a function.

_Examples 1: A simple constructor_

```lua
class "Account" {
	public {
		__construct = function(self, initialBalance)
			self.balance = initialBalance -- Now every time we create a new Account it will have the initial balance you pass to the new function.
		end;
		
		getBalance = function(self)
			return self.balance
		end;
	};
	private {
		balance = 0;
	};
}

local account = Account.new(512)
print(account:getBalance()) -- 512 !!!
```

> The constructor can be restricted by access modifiers. This means that a private constructor cannot be called by anyone but the containing class, and that a protected constructor can only be called by the containing class or it's children.

_Examples 2: Constructors with inheritance_
```lua
class "Account" {
	public {
		__construct = function(self, initialBalance)
			self.balance = initialBalance -- Now every time we create a new Account it will have the initial balance you pass to the 'new' function.
		end;
		
		getBalance = function(self)
			return self.balance
		end;
	};
	private {
		balance = 0;
	};
}

class "SavingsAccount" extends "Account" {
    public {
        __construct = function(self, initialBalance, interestRate)
        	self.Account(initialBalance) -- Call the parent class constructor.
        	
			self.interest = interestRate
        end;
        
        getInterest = function(self)
        	return self:getBalance() / 100 * self.interest
        end;
    };
    private {
        interest = 0;
    };
}

local account = SavingsAccount.new(512, 1.9)
print(account:getInterest())
```
> Because SIMPLOO has multiple inheritance, you have to manually call the constructor of each parent you inherit from.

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
-- now eventually the print will show up in the console..!
```

An important fact about finalizers is that they will not get called immediately after you stop using your class. Lua has a build-in mechanism called the _garbage collector_ that takes care of cleaning up unused variables. However, the garbage collector only runs _periodically and at unpredictable intervals_. This means that your class will not be finalized until the garbage collector decides it's time to run. Also keep in mind that there is no guarantee that __finalize will run at all when you terminate your Lua host program.

> In the case that you want to run the garbage collector quicker, and thus finalize unused instances quicker, you can call the `collectgarbage()` function. This function does nothing more but force the garbage collection to look for unused variables and free them. You can put this function in some kind of timer that runs a few times per second in order to speed up finalization, at the cost of a little performance.