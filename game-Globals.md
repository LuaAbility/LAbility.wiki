해당 문서에서는 game Globals의 사용법을 알려드립니다.
game Globals은 하위 함수들이 게임과 관련된 내용으로 구성되어있습니다.
```lua
game.{함수}(인자1, 인자2, 인자3, ...)
```

### getAbilityList
getAbilityList는 현재 플러그인이 불러온 능력 리스트를 가져옵니다.\
원본값으로 가져오기 때문에, util Globals의 getTableFromList를 통해 변환해야합니다.
```lua
abilityList = util.getTableFromList(game.getAbilityList())
```

### getPlayers
getPlayers는 현재 생존한 플레이어들을 가져옵니다.\
원본값으로 가져오기 때문에, util Globals의 getTableFromList를 통해 변환해야합니다.
```lua
players = util.getTableFromList(game.getPlayers())
```

### getAllPlayers
getAllPlayers는 LAbility 게임에 참여하는 모든 플레이어들을 가져옵니다.\
원본값으로 가져오기 때문에, util Globals의 getTableFromList를 통해 변환해야합니다.
```lua
players = util.getTableFromList(game.getAllPlayers())
```

### getPlayer
getPlayer는 Bukkit API의 Player를 LAbility의 Player로 변환합니다.
```lua
function playerDead(ability, event)
  player = game.getPlayer(event.getEntity())
end
```

### checkCooldown
checkCooldown는 능력 발동을 확인 하고, 재사용 대기시간을 관리하는 중요한 함수입니다.
다음 조건을 모두 만족해야 값이 true로 반환되며, 하나라도 불만족시 false가 출력됩니다.
1. 스크립트 주인 플레이어 / 확인 대상 플레이어가 동일인일 경우
2. 확인 대상 플레이어가 인자값의 능력을 보유 중인 경우
3. 능력의 함수 ID의 재사용 대기시간이 종료된 경우

인자 값
1. 스크립트 주인 플레이어
2. 확인 대상 플레이어
3. 시전 능력
4. 시전 능력의 ID
```lua
function panelty(LAPlayer, event, ability, id)
  if event:getItem():getType():toString() == "COOKED_PORKCHOP" or event:getItem():getType():toString() == "PORKCHOP" then
    if game.checkCooldown(LAPlayer, game.getPlayer(event:getPlayer()), ability, id) then
      event:getPlayer():addPotionEffect(newInstance("$.potion.PotionEffect", {effect.BLINDNESS, 100, 0}))
    end
  end
end
```

### changeAbility
changeAbility는 플레이어의 능력을 변경하는 함수입니다.

인자 값
1. 대상 플레이어
2. 대상 플레이어의 변경할 능력
3. 추가할 능력의 ID
4. 대상 플레이어의 모든 능력 제거 여부
```lua
function playerDead(ability, event)
  local damageEvent = e:getEntity():getLastDamageCause()
  local damager = damageEvent:getDamager()
  if damager:getType():toString() == "PLAYER"
    game.changeAbility(damager, a, "LA-MW-015", true)
  end
end
```

### removeAbility
removeAbility는 플레이어의 능력을 제거하는 함수입니다.

인자 값
1. 대상 플레이어
2. 대상 플레이어의 제거할 능력
3. 대상 플레이어의 모든 능력 제거 여부
```lua
function playerDead(ability, event)
  local damageEvent = e:getEntity():getLastDamageCause()
  local damager = damageEvent:getDamager()
  local playerAbilities = util.getTableFromList(plugin.getPlayer(damager):getAbility())
  if damager:getType():toString() == "PLAYER"
    game.removeAbility(damager, playerAbilities[1], false)
  end
end
```

### removeAbilityAsID
removeAbilityAsID는 능력의 ID로 플레이어의 능력을 제거하는 함수입니다.

인자 값
1. 대상 플레이어
2. 대상 플레이어의 제거할 능력 ID
```lua
game.removeAbilityAsID(player, "LA-HS-010")
```

### addAbility
addAbility는 플레이어의 능력을 추가하는 함수입니다.

인자 값
1. 대상 플레이어
2. 추가할 능력의 ID
```lua
function playerDead(ability, event)
  local damageEvent = e:getEntity():getLastDamageCause()
  local damager = damageEvent:getDamager()
  local playerAbilities = util.getTableFromList(plugin.getPlayer(damager):getAbility())
  if damager:getType():toString() == "PLAYER"
    game.addAbility(damager, "LA-MW-015")
  end
end
```

### hasAbility
hasAbility는 플레이어가 능력을 보유 중인지 확인하는 함수입니다.

인자 값
1. 대상 플레이어
2. 체크할 능력의 ID
```lua
local players = util.getTableFromList(plugin.getPlayers())
for 1 = 1, #players do
  if game.hasAbility(players[i], "LA-BOMB") then game.eliminatePlayer(players[i]:getPlayer())
end
```

### getPlayerAbility
getPlayerAbility는 플레이어의 능력 리스트를 가져옵니다.\
원본값으로 가져오기 때문에, util Globals의 getTableFromList를 통해 변환해야합니다.

인자 값
1. 대상 플레이어
```lua
function playerDead(ability, event)
  local abilityList = util.getTableFromList(game.getPlayerAbility())
end
```

### sendActionBarMessage
sendActionBarMessage는 플레이어의 액션 바에 메세지를 출력합니다.

인자 값
1. 대상 플레이어
2. 텍스트
```lua
function playerHit(ability, event)
  local damagee = damageEvent:getEntity()
  local damager = damageEvent:getDamager()
  if damagee:getType():toString() == "PLAYER" and damager:getType():toString() == "PLAYER" 
    game.sendActionBarMessage(damagee, "나를 때린 플레이어 : " .. damager:getName())
  end
end
```

### sendActionBarMessageToAll
sendActionBarMessageToAll는 모든 플레이어의 액션 바에 메세지를 출력합니다.

인자 값
1. 텍스트
```lua
function seeker(player)
  game.sendActionBarMessageToAll("술래 : " .. player:getName())
end
```

### sendMessage
sendMessage는 플레이어에게 메세지를 전달합니다.

인자 값
1. 대상 플레이어
2. 텍스트
```lua
function playerHit(ability, event)
  local damagee = damageEvent:getEntity()
  if damagee:getType():toString() == "PLAYER"
    game.sendMessage(damagee, "아야!")
  end
end
```

### broadcastMessage
broadcastMessage는 모든 플레이어에게 메세지를 전달합니다.

인자 값
1. 텍스트
```lua
plugin.registerRuleTimer(6000, function()
  godMode = false
  game.broadcastMessage("§4[§cLAbility§4] §c무적시간이 종료되었습니다. 이제 데미지를 입습니다.")
end)
```

### isAbilityItem
isAbilityItem는 능력 발동 아이템을 체크하는 중요한 함수입니다.\
능력 발동 아이템 통일 여부가 true일 경우, 통일된 아이템과 같은지 비교합니다.\
false일 경우에는 해당 함수에 작성된 아이템과 비교합니다.

인자 값
1. 확인할 아이템
2. 능력 발동 대상 아이템
```lua
function playerClick(ability, event)
  if event:getItem() ~= nil then
    if game.isAbilityItem(event:getItem(), "SHEARS") then
      game.sendMessage(event:getPlayer(), "가위에 베였습니다.")
      event:getPlayer():damage(1)
    end
  end
end
```

### eliminatePlayer
eliminatePlayer는 대상 플레이어를 탈락시킵니다.

인자 값
1. 대상 플레이어
```lua
function playerDead(ability, event)
  game.eliminatePlayer(e:getEntity())
  game.broadcastMessage("§4[§cLAbility§4] §c" .. e:getEntity():getName() .. "님이 탈락하셨습니다.")
end
```

### endGame
endGame는 게임을 종료시킵니다.
```lua
function playerDead(ability, event)
  local players = util.getTableFromList(game.getPlayers())
  if #players < 2 then game.endGame() end
end
```