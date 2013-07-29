```
	interface "MoneyStorage" {
		protected {
			vault = {};

			addBalance = function(self, customer, amount) end;
			removeBalance = function(self, customer, amount) end;
			getBalance = function(self, customer) end;
		};
	}

	interface "ATMStorage" extends "MoneyStorage" {
		public {
			depositMoney = function(self, customer, amount) end;
			withdrawMoney = function(self, customer, amount) end;
			lookupMoney = function(self, customer) end;
		};
	}

	class "Bank" implements "MoneyStorage" {
		protected {
			vault = {};

			addBalance = function(self, customer, amount)
				self.vault[customer] = (self.vault[customer] or 0) + amount
				print("Added balance for " .. customer .. "!")
			end;

			removeBalance = function(self, customer, amount)
				self.vault[customer] = (self.vault[customer] or 0) - amount
			end;

			getBalance = function(self, customer)
				return self.vault[customer]
			end;
		};
	}

	class "ATM" extends "Bank" implements "ATMStorage" {
		public {
			depositMoney = function(self, customer, amount)
				self:addBalance(customer, amount)
			end;

			withdrawMoney = function(self, customer, amount)
				self:removeBalance(customer, amount)
			end;

			lookupMoney = function(self, customer)
				return self:getBalance(customer)
			end;
		};
	}


	local atm = ATM.new()
	atm:depositMoney("Charley", 200)
	atm:withdrawMoney("Charley", 25)

	print("Balance: ", atm:lookupMoney("Charley"))
```