##### [<< Home](Home)
# Reactor API


- [Reactor API](#reactor-api)
  - [`getOut` - get current output of reactor, and units (`Eu/t` for single mode and `H/t` for fluid mode).](#getout---get-current-output-of-reactor-and-units-eut-for-single-mode-and-ht-for-fluid-mode)
  - [`getHeat` - get current heat and maximum heat.](#getheat---get-current-heat-and-maximum-heat)
  - [`getFluidCold` - get information about cold coolant: name, amount, capacity.](#getfluidcold---get-information-about-cold-coolant-name-amount-capacity)
  - [`getFluidHot` - get information about hot coolant: name, amount, capacity.](#getfluidhot---get-information-about-hot-coolant-name-amount-capacity)
  - [`getFuelRemainig` - get least duration of uranium or MOX cells.](#getfuelremainig---get-least-duration-of-uranium-or-mox-cells)
  - [`hasDepleted` - return true, if reactor has depleted uranium or MOX cells](#hasdepleted---return-true-if-reactor-has-depleted-uranium-or-mox-cells)
  - [`isActive` - return true, if reactor is active.](#isactive---return-true-if-reactor-is-active)
  - [`getSizeInvertory` - get size internal invertory of reactor](#getsizeinvertory---get-size-internal-invertory-of-reactor)
  - [`getStackInSlot` - get information about reactor component in slot: name, count, durability, maximal damage](#getstackinslot---get-information-about-reactor-component-in-slot-name-count-durability-maximal-damage)
  - [`getStatePrototype` - get status from all `prototype heat vent v2` into reactor](#getstateprototype---get-status-from-all-prototype-heat-vent-v2-into-reactor)
  - [`setStatePrototype` - set status for all `prototype heat vent v2` into reactor](#setstateprototype---set-status-for-all-prototype-heat-vent-v2-into-reactor)

## `getOut` - get current output of reactor, and units (`Eu/t` for single mode and `H/t` for fluid mode).

```lua
reactor = peripheral.wrap("<where-reactor>") -- see ComputerCraft Wiki

out, out_units = reactor.getOut()

print("Out: "..out..out_units) -- print example: "Out: 3600Eu/t"
```

## `getHeat` - get current heat and maximum heat.

```lua
heat, max_heat = reactor.getHeat()

percent = (heat * 100) / max_heat -- calculating percent of heating

print("Heat: "..percent.."%") -- print example: "Heat: 5%"
```

## `getFluidCold` - get information about cold coolant: name, amount, capacity.
> *Note: amount and capacity return in `mB` units.*
```lua
cold_name, cold_amount, cold_capacity = reactor.getFluidCold()

percent = (cold_amount * 100) / cold_capacity -- calculating percent of fluid

print(cold_name.. ": " ..percent.."%") -- print example: "coolant: 80%"
```

## `getFluidHot` - get information about hot coolant: name, amount, capacity.
> *Note: amount and capacity return in `mB` units.*
```lua
hot_name, hot_amount, hot_capacity = reactor.getFluidHot()

percent = (hot_amount * 100) / hot_capacity -- calculating percent of fluid

print(hot_name.. ": " ..percent.."%") -- print example: "hot_coolant: 20%"
```

## `getFuelRemainig` - get least duration of uranium or MOX cells.

> *usaly equal remainig time in seconds*
```lua
remainig = reactor.getFuelRemaining()
print("remainig: "..remainig) -- example print: "remainig: 1587"
```

## `hasDepleted` - return true, if reactor has depleted uranium or MOX cells
```lua
has_depleted = reactor.hasDepleted()

if has_depleted then
    -- some action (I recommend turn off reactor)
end
```

## `isActive` - return true, if reactor is active.

> *Note: if redstone signal for reactor is off, it doesnt mean that reactor is not active. Reactor is active while internal processes is not finished (ex. cooling components)*

```lua
active = reactor.isActive()

if not active then
    error("reactor is not active")
end
```

## `getSizeInvertory` - get size internal invertory of reactor

```lua
size = reactor.getSizeInvertory()

print("size: "..size) -- print example: "size: 54"
```

## `getStackInSlot` - get information about reactor component in slot: name, count, durability, maximal damage

> *Note: indexing of slots start from first row, first column (only accessible cells)*

```lua
item_name, item_count, item_durability, item_max_damage = reactor.getStackInSlot(5) -- get information about item in 5th slot

durability_percent = (item_durability * 100) / item_max_damage

print(item_name..": "..durability_percent) -- print example: "prototype_heat_vent: 85%"
```

## `getStatePrototype` - get status from all `prototype heat vent v2` into reactor

> *Note: if few vents has different status, return average status*

```lua
status = reactor.getStatePrototype()

if status < 0.5 then
    -- some actions
end
```

## `setStatePrototype` - set status for all `prototype heat vent v2` into reactor

```lua
reactor.setStatePrototype(0.6)
```
