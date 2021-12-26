## plugin Globals
해당 문서에서는 plugin Globals의 사용법을 알려드립니다.
plugin Globals은 하위 함수들이 플러그인과 관련된 내용으로 구성되어있습니다.
```lua
plugin.{함수}(인자1, 인자2, 인자3, ...)
```

### 개발 관련
#### getServer
getServer는 현재 플러그인이 실행중인 서버를 가져올 수 있습니다.\
리턴 값 : 플러그인이 실행중인 서버 instance (org.bukkit.Server)
```lua
serverInstance = plugin.getServer()
```

#### getPlugin
getPlugin는 해당 플러그인을 불러올 수 있습니다.\
리턴 값 : 플러그인 instance
```lua
pluginInstance = plugin.getPlugin()
```

***

### 능력 관련
#### registerEvent
registerEvent는 능력의 주요 액티브 기능을 담당합니다.\
등록된 이벤트가 발생할 경우, 해당 LuaFunction을 실행합니다.

인자 값
1. 해당 기능을 가질 능력 (대개 main에서 전달받습니다.)
2. 발동되는 이벤트
3. 발동 후 재발동 대기시간 (단위  : 1/20초)
4. 발동 시 실행할 함수 (인자 값으로 1, 2번의 인자값을 받습니다. 즉, 발동된 능력과 이벤트를 전달받습니다.)
```lua
material = import("$.Material")
effect = import("$.potion.PotionEffectType")

function penalty(ability, event)
  if event:getItem():getType() == material.COOKED_PORKCHOP or event:getItem():getType() == material.PORKCHOP then
    if game.checkCooldown(event:getPlayer(), ability, 0) then
      local potionEffect = newInstance("$.potion.PotionEffect", { effect.BLINDNESS, 100, 0 } )
      event:getPlayer():addPotionEffect(potionEffect)
    end
  end
end

plugin.registerEvent(abilityData, "PlayerItemConsumeEvent", 0, penalty)
```

#### addPassiveScript
addPassiveScript는 능력의 주요 패시브 기능을 담당합니다.\
게임 시작후 바로 발동되며, 이후 딜레이마다 반복됩니다.

인자 값
1. 해당 기능을 가질 능력 (대개 main에서 전달받습니다.)
2. 발동 후 재발동 대기시간 (단위  : 1/20초) 이 때 값이 0일 경우, 게임 시작 / 능력 획득 시 한번만 실행되며, 이후 실행되지 않습니다.
3. 발동 시 실행할 함수 (인자 값으로 1, 2번의 인자값을 받습니다. 즉, 발동된 능력과 이벤트를 전달받습니다.)
```lua
effect = import("$.potion.PotionEffectType")

plugin.addPassiveScript(abilityData, 1, function(player)
  if (player:hasPotionEffect(effect.WITHER)) then player:removePotionEffect(effect.WITHER) end
end)
```

#### onPlayerEnd
onPlayerEnd는 플레이어 탈락 시 실행되는 코드입니다.\
보통 플레이어 탈락 후 플레이어의 채력, 속도 등의 설정을 해제하는데 사용됩니다.

인자 값
1. 해당 기능을 가질 능력 (대개 main에서 전달받습니다.)
2. 발동 시 실행할 함수 (인자 값으로 1, 2번의 인자값을 받습니다. 즉, 발동된 능력과 이벤트를 전달받습니다.)
```lua
plugin.onPlayerEnd(abilityData, function(player)
  attribute = import("$.attribute.Attribute")

  p:getPlayer():getAttribute(attribute.GENERIC_MAX_HEALTH):setBaseValue(p:getPlayer():getAttribute(attribute.GENERIC_MAX_HEALTH):getDefaultValue())
end)
```

***

### 룰 관련
#### registerRuleEvent
registerRuleEvent는 룰의 주요 기능을 담당합니다.\
등록된 이벤트가 발생할 경우, 해당 LuaFunction을 실행합니다.

인자 값
1. 발동되는 이벤트
2. 발동 시 실행할 함수 (인자 값으로 1, 2번의 인자값을 받습니다. 즉, 발동된 능력과 이벤트를 전달받습니다.)
```lua
godMode = true

plugin.registerRuleEvent("EntityDamageEvent", function(e)
  if e:getEntity():getType():toString() == "PLAYER" and godMode then
   e:setCancelled(true)
  end
end)
```

#### registerRuleTimer
registerRuleTimer는 룰의 주요 기능을 담당합니다.\
게임 시작 후 설정한 시간이 지나면, 해당 LuaFunction을 실행합니다.

인자 값
1. 실행 시간 (단위  : 1/20초)
2. 실행할 함수 (인자 값으로 1, 2번의 인자값을 받습니다. 즉, 발동된 능력과 이벤트를 전달받습니다.)
```lua
godMode = true

plugin.registerRuleTimer(6000, function()
  godMode = false
  game.broadcastMessage("§4[§cLAbility§4] §c무적시간이 종료되었습니다. 이제 데미지를 입습니다.")
end)
```

#### registerRuleLoopTimer
registerRuleLoopTimer는 룰의 주요 기능을 담당합니다.\
일정 시간마다 해당 LuaFunction을 실행합니다. 게임이 종료될 때 까지 반복됩니다.

인자 값
1. 반복 실행 시간 (단위  : 1/20초)
2. 게임 시작 시 1회 실행 여부
3. 실행할 함수 (인자 값으로 1, 2번의 인자값을 받습니다. 즉, 발동된 능력과 이벤트를 전달받습니다.)
```lua
timeCount = 1
plugin.registerRuleLoopTimer(6000, false, function()
  godMode = false
  game.broadcastMessage("§2[§aLAbility§2] §a게임 시작 " .. (timeCount * 5) .. "분 경과")
  timeCount = timeCount + 1
end)
```

***
### 옵션 관련
#### raffleAbilityOption
raffleAbilityOption는 능력 뽑기 여부를 정합니다.

인자 값
1. 능력 추첨 여부
```lua
plugin.raffleAbilityOption(true)
```

#### skipYesOrNoOption
skipYesOrNoOption는 플레이어의 능력 변경권을 결정합니다.

인자 값
1. 능력 변경 스킵 여부
```lua
plugin.skipYesOrNoOption(false)
```

#### abilityAmountOption
abilityAmountOption는 능력 뽑기에 관한 룰을 정합니다.

인자 값
1. 능력 추첨 개수
2. 플레이어 간 능력 중복 여부
```lua
plugin.abilityAmountOption(1, false)
```

#### abilityItemOption
abilityItemOption는 능력 발동 시 사용되는 아이템에 대한 옵션입니다.

인자 값
1. 능력 아이템 통일 여부
2. 통일 시 사용할 아이템
```lua
local material = import("$.Material")
plugin.abilityItemOption(false, material.IRON_INGOT)
```

#### abilityCheckOption
abilityCheckOption는 플레이어가 능력을 확인할 수 있는지 여부를 설정합니다.

인자 값
1. 플레이어 능력 확인 가능 여부
```lua
plugin.abilityCheckOption(true)
```

#### cooldownMultiplyOption
cooldownMultiplyOption는 능력 액티브 재사용 대기시간에 대한 옵션입니다.

인자 값
1. 재사용 대기시간 배율
```lua
plugin.cooldownMultiplyOption(1.0)
```
