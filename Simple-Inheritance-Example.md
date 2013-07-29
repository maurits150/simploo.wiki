```
	class "Person" {
		private {
			name = "";
			age = 0;
			gender = "";
		};

		public {
			Person = function(self, name, age, gender)
				self.name = name
				self.age = age
				self.gender = gender
			end;

			introduceYourself = function(self)
				print("Hello, my name is " .. self.name .. " and I'm " .. self.age .. " years old.")
			end;
		};
	}

	class "Citizen" extends "Person" {
		private {
			address = "";
			country = "";
		};

		public {
			Citizen = function(self, name, age, gender, address, country)
				self.super(name, age, gender)

				self.address = address
				self.country = country
			end;

			sayLocation = function(self)
				print("My current address is " .. self.address .. " which is situated in " .. self.country)
			end;
		}
	}



	local citizen = Citizen.new("John Doe", 31, "male", "23 Down Street", "United States")
	citizen:introduceYourself()
	citizen:sayLocation()
```