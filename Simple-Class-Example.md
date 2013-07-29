```
	class "Bank" {
		private {
			vault = {};
		};

		public {
			addBalance = function(self, customer, amount)
				self.vault[customer] = (self.vault[customer] or 0) + amount
			end;

			removebalance = function(self, customer, amount)
				self.vault[customer] = (self.vault[customer] or 0) - amount
			end;

			getBalance = function(self, customer)
				return self.vault[customer] or 0
			end;
		};
	}

	local bank = Bank.new()
	bank:addBalance("John", 10)
	bank:removebalance("John", 3)

	print("The bank balance of John is: " .. bank:getBalance("John"))
```