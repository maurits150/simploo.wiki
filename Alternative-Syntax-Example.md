```
	-- Initialize a parent class.
	local entityClass = class("Entity")

	-- Finalize the parent class.
	entityClass()
	
	
	-- Initialize a child class.
	local personClass = class("Person", {extends = "Entity"})

	-- Set private member variables
	---- Method 1:
	personClass.private.timesSpoken = 0
	---- Method 2:
	personClass.private({
		world = "Earth"
	})

	-- Set public variables
	---- Method 1:
	function personClass.public:speak()
		self.timesSpoken = self.timesSpoken + 1

		print("Hello " .. self.world)
		print(string.format("I've spoken %d times!", self.timesSpoken))
	end

	---- Method 2
	personClass.public({
		setWorld = function(self, world)
			self.world = world
		end
	})

	-- Register the class.
	personClass()


	-- Create a new class instance and call our demo function.
	local person = Person()
	person:setWorld("Mars")
	person:speak()
	person:setWorld("Venus")
	person:speak()
```