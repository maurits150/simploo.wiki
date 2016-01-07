This page will guide you through access modifiers in SIMPLOO. The only thing you need is a basic understanding of Lua and object oriented programming.

### Background

What's generally perceived as an important feature of any object-oriented language is the ability to hide the internal workings of a class from outside view, also known as encapsulation. For example; if we look at a bank account in the terms of security, you wouldn't want anyone to be able to be able to modify their balance without restrictions. The only way you'd want someone to be able to modify their account balance is by using the provided withdraw and deposit functionality, which in turn assures no-one can withdraw more than they own or deposit huge amounts without triggering alarm bells.

### Access Modifiers

SIMPLOO provides you with the standard set of access modifiers:
* public - allow anyone to access the given members
* protected - allow the containing class and it's children to access the given members
* private - only allow the containing class to access the given members

> Members which haven't been enclosed by an access modifier will default to **public**.

### Usage
To use access modifiers, you simple have to type the modifier name, and enclose any members to which you want to apply the modifier in curly brackets. Don't forget to end your curly brackets with a `;`!

```lua
class "Person" {
	public { -- The following members can be accessed by anyone.
		askName = function(self)
			print("My name is " .. self.name) -- Because askName() is a public function that's part of the class, it does have access to it's own private variables.
		end;
		
		askSecret = function(self)
			print("I'm sorry but I'm not telling you my secret.") -- Some things aren't to be told.
		end;
	};
	
	private { -- The following members are restricted to the Person only.
		name = "John";
		secret = "My pin code is 2858"; -- If this is your pin code then SIMPLOO became popular. :)
	};
}

local person = Person.new()
person:askName() -- Ask the person for his/her name.
person:askSecret() -- Ask the person nicely for his/her secret. He probably won't tell you.

print(person.secret) -- Attempt to rip the secret out of the person's brain (this will cause an error)!
```
