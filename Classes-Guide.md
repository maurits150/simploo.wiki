## Getting Started

So you're interested in using SIMPLOO? Great!

This page will guide you through the basics of SIMPLOO.
The only thing you need is a basic understanding of Lua and object oriented programming.

### A Simple Class

Let's say you want to recreate an easy to understand concept such as a bank account in Lua.
The usual way to create such a concept in lua requires you to:
- create a metatable (which holds your deposit/withdrawal/getbalance functions)
- create a table to hold your balance, and...
- create a function to initialize a new instance

For example:
```lua
Account = {}
Account.__index = Account

function Account.create()
    local account = {} 
    account.balance = 0

    return setmetatable(account, Account)
end

function Account:deposit(amount)
    self.balance = self.balance + amount
end

function Account:getBalance()
    return self.balance
end

-- create and use an Account
acc = Account.create()
acc:deposit(100)
print(acc:getBalance())
```

SIMPLOO can simplify this process by providing you with an easy to use syntax which is very similar to other object oriented programming languages. The added benefit of this, is that SIMPLOO adds an extra abstraction layer that prevents you from having to think about metatables completely.

So here's an Account class in SIMPLOO:
```lua
class "Account" { -- Define a new class 'Account'
    public { -- We want the members enclosed in these brackets to have public access (to be accessible by everyone)
        deposit = function(self, amount) -- Define a new member called deposit, and assign it to a function. self will be an instance of our class
            self.balance = self.balance + amount -- take our member called balance, and add an amount
        end;
        
        withdraw = function(self, amount)
            self.balance = self.balance - amount
        end;
        
        getBalance = function(self)
            return self.balance
        end;
    };
    private { -- We want the members enclosed in these brackets to have private access (to be accessible by only this class)
        balance = 0; -- Define a new member called balance, and give it a default value of 0.
    };
}
```

What's nice to mention is that this is completely valid Lua. You only have to remember that after every member declaration or modifier, you have to add a trailing `;` to mark it as a table entry, because we're essentially using a big table here to define our implementation. I personally use `;` when I work with tables that define a class, and `,` when I work with tables that hold a collection of data. Both are valid ways to separate table entries.

To play with your new class, you can instantiate it and try out some class methods!

```lua
local account = Account.new()

account:deposit(100)
account:withdraw(25)
print(account:getBalance()) -- 75 !!
```
