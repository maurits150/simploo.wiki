```
	do
		local inventoryItem = interface("InventoryItem")

		inventoryItem.private.slotWidth = 0;
		inventoryItem.private.slotHeight = 0;

		inventoryItem.register()
	end

	do
		local inventory = class("Inventory")

		inventory.private({
			width = 0;
			height = 0;
			items = {};
		})

		function inventory.private:rectOverlap(aX1, aY1, aW, aH, bX1, bY1, bW, bH)
			local aX2 = aX1 + aH
			local aY2 = aY1 + aW
			local bX2 = bX1 + bH
			local bY2 = bY1 + bW

			return aX1 < bX2 and aX2 > bX1 and aY1 < bY2 and aY2 > bY1
		end

		function inventory.private:itemOverlap(item, aX1, aY1, aW, aH)
			return self:rectOverlap(aX1, aY1, aW, aH, item.x, item.y, item.w, item.h)
		end


		function inventory.public:Inventory(width, height)
			self.width = width;
			self.height = height;
		end

		function inventory.public:addItem(item, x, y)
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
		end

		function inventory.public:removeItem(item)
			self.items[item] = nil

			return true
		end

		function inventory.public:getItem(x, y)
			for k, v in pairs(self.items) do
				if self:rectOverlap(v.x, v.y, v.w, v.h, x, y, 1, 1) then
					return v
				end
			end
		end

		function inventory.public:debugPrint()
			local s = ""
			for x=1, self.width do
				for y=1, self.height do
					if self:getItem(x, y) then
						s = s .. "(*)"
					else
						s = s .. "( )"
					end
				end
				s = s .. "\n"
			end

			print(s)
		end

		inventory.register()
	end

	do
		local item = class("Item", {implements = "InventoryItem"})

		item.private.slotWidth = 3;
		item.private.slotHeight = 2;
		
		item.register()
	end

	local item_1 = Item.new()
	local item_2 = Item.new()
	local item_3 = Item.new()

	local inv = Inventory.new(8, 8)

	print("Adding item 1 returned: ", inv:addItem(item_1, 2, 2))
	print("Adding item 2 returned: ", inv:addItem(item_2, 5, 2))
	print("Adding item 3 returned: ", inv:addItem(item_2, 2, 3))

	inv:debugPrint()
```