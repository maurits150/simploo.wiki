```
	interface "Machine" {
		-- The value of interface members doesn't matter,
		-- as long as the lua type (and in the case of functions, function arguments) are what you want to see implemented.
		private {
			enabled = false;
		};

		public {
			setEnabled = function(self, enabled) end;

			doPrintMessage = function(self, message) end;
		};
	}

	class "Computer" implements "Machine" {
		private {
			enabled = false;
		};

		public {
			Computer = function(self)
			end;

			setEnabled = function(self, enabled)
				self.enabled = enabled;
			end;

			doPrintMessage = function(self, message)
				print(message)
			end;
		};
	}

	local computer = Computer()
	computer:doPrintMessage("Hello World")
```