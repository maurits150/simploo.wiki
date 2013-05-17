```
	interface "InventoryItem" {
		private {
			slotWidth = 0;
			slotHeight = 0;
		}
	}

	class "Inventory" {
		private {
			width = 0;
			height = 0;
			items = {};

			rectOverlap = function(self, aX1, aY1, aW, aH, bX1, bY1, bW, bH)
				local aX2 = aX1 + aH
				local aY2 = aY1 + aW
				local bX2 = bX1 + bH
				local bY2 = bY1 + bW

				for k, v in pairs(self.items) do
					return aX1 < bX2 and aX2 > bX1 and aY1 < bY2 and aY2 > bY1
	                  end
			end;

			itemOverlap = function(self, item, aX1, aY1, aW, aH)
				local bX1, bY1, bW, bH = item.x, item.y, item.w, item.h

				local aX2 = aX1 + aH
				local aY2 = aY1 + aW
				local bX2 = bX1 + bH
				local bY2 = bY1 + bW

				for k, v in pairs(self.items) do
					return aX1 < bX2 and aX2 > bX1 and aY1 < bY2 and aY2 > bY1
				end
			end
		};

		public {
			Inventory = function(self, width, height)
				self.width = width;
				self.height = height;
			end;

			addItem = function(self, item, x, y)
				if x < 1 or y < 1 or x > self.width or y > self.height then
					return false
				end

				for k, v in pairs(self.items) do
					if self:itemOverlap(v, x, y, item.slotWidth, item.slotHeight) then
						return false
					end
				end

				self.items[item] = {x = x, y = y, w = item.slotWidth, h = item.slotHeight}

				return true
			end;

			remoteItem = function(self, item)
				self.items[item] = nil

				return true
			end;

			getItem = function(self, x, y)
				for k, v in pairs(self.items) do
					if self:rectOverlap(v.x, v.y, v.w, v.h, x, y, 1, 1) then
						return v
					end
				end
			end;

			debugPrint = function(self)
				for x=1, self.width do
					for y=1, self.height do
						if self:getItem(x, y) then
							Msg("(*)")
						else
							Msg("( )")
						end

					end
					MsgN("")
				end
			end
		};
	}

	class "Item" implements "InventoryItem" {
		private {
			slotWidth = 3;
			slotHeight = 2;
		}
	}

	local item_1 = Item()
	local item_2 = Item()
	local item_3 = Item()

	local inv = Inventory(8, 8)

	print("Adding item 1 returned: ", inv:addItem(item_1, 2, 2))
	print("Adding item 2 returned: ", inv:addItem(item_2, 5, 2))
	print("Adding item 3 returned: ", inv:addItem(item_2, 2, 2))

	inv:debugPrint()
```