```
	interface "InventoryItem" {
		private {
			m_nSlotWidth = 0;
			m_nSlotHeight = 0;
		};

		public {
			getSlotWidth = function(self) end;
			getSlotHeight = function(self) end;
		}
	}

	class "Inventory" {
		private {
			m_nWidth = 0;
			m_nHeight = 0;
			m_aItems = {};

			rectOverlap = function(self, aX1, aY1, aW, aH, bX1, bY1, bW, bH)
				local aX2 = aX1 + aH
				local aY2 = aY1 + aW
				local bX2 = bX1 + bH
				local bY2 = bY1 + bW

				return aX1 < bX2 and aX2 > bX1 and aY1 < bY2 and aY2 > bY1
			end;

			itemOverlap = function(self, item, aX1, aY1, aW, aH)
				return self:rectOverlap(aX1, aY1, aW, aH, item.x, item.y, item.w, item.h)
			end
		};

		public {
			Inventory = function(self, width, height)
				self.m_nWidth = width;
				self.m_nHeight = height;
			end;

			addItem = function(self, item, x, y)
				if x < 1 or y < 1 or x > self.m_nWidth or y > self.m_nHeight then
					return false
				end

				for k, v in pairs(self.m_aItems) do
					if self:itemOverlap(v, x, y, item:getSlotWidth(), item:getSlotHeight()) then
						return false
					end
				end

				self.m_aItems[item] = {x = x, y = y, w = item:getSlotWidth(), h = item:getSlotHeight()}

				return true
			end;

			remoteItem = function(self, item)
				self.m_aItems[item] = nil

				return true
			end;

			getItem = function(self, x, y)
				for k, v in pairs(self.m_aItems) do
					if self:rectOverlap(v.x, v.y, v.w, v.h, x, y, 1, 1) then
						return v
					end
				end
			end;

			debugPrint = function(self)
				for x=1, self.m_nWidth do
					for y=1, self.m_nHeight do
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
			m_nSlotWidth = 3;
			m_nSlotHeight = 2;
		};

		public {
			getSlotWidth = function(self)
				return self.m_nSlotWidth
			end;
			getSlotHeight = function(self)
				return self.m_nSlotHeight
			end;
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