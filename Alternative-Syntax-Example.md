```
	-- Initialize a new class.
	local class = class("Person")

	-- Set private member variables
	---- Method 1:
	class.private.timesSpoken = 0
	---- Method 2:
	class.private({
		world = "Earth"
	})

	-- Set public variables
	---- Method 1:
	function class.public:speak()
		self.timesSpoken = self.timesSpoken + 1

		print("Hello " .. self.world)
		print(string.format("I've spoken %d times!", self.timesSpoken))
	end

	---- Method 2
	class.public({
		setWorld = function(self, world)
			self.world = world
		end
	})

	-- Register the class.
	class()


	-- Create a new class instance and call our demo function.
	local person = Person()
	person:setWorld("Mars")
	person:speak()
	person:setWorld("Venus")
	person:speak()
```