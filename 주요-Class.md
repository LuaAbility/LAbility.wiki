### Ability
#### abilityID
능력 ID 입니다.
```lua
ability.abilityID
```

#### abilityType
능력 타입 입니다.
```lua
ability.abilityType
```

#### abilityName
능력 이름 입니다.
```lua
ability.abilityName
```

#### abilityRank
능력 랭크 입니다.
```lua
ability.abilityRank
```

#### abilityDesc
능력 설명 입니다.
```lua
ability.abilityDesc
```

#### sync(useSync) : v0.8 부터 사용 가능합니다.
능력 스크립트를 실시간으로 리로드할 지 결정합니다.\
Init 함수에서 사용해주세요.

sync 사용 시 장점 : 실시간으로 능력의 값, 이펙트 등 스크립트 자체를 플러그인 리로드 없이 수정 및 적용 가능\
sync 사용 시 단점 : 수시로 스크립트를 리로드 하기 때문에 Lua 스크립트에서 변수 사용 불가능 (LAPlayer의 변수 시스템을 사용해야 함)\
sync 미사용 시 장점 : Lua 스크립트의 변수를 사용할 수 있음\
sync 미사용 시 단점 : 스크립트 수정 시 플러그인을 리로드 해야 새로운 스크립트가 적용됨\

인자 값
1. 실시간 리로드 여부
```lua
ability.sync(true)
```


#### resetCooldown()
능력에서 모든 함수의 재사용 대기시간을 초기화 합니다.
```lua
ability.resetCooldown()
```

#### resetCooldown(ID)
능력에서 특정 함수의 재사용 대기시간을 초기화 합니다.

인자 값
1. 함수 ID
```lua
ability.resetCooldown(ID)
```

#### setTime(ID, time)
능력에서 특정 함수의 남은 재사용 대기시간을 설정합니다.

인자 값
1. 함수 ID
2. 경과한 재사용 대기시간 (단위 : 틱, 1/20초)
```lua
ability.setTime(ID, 200)
```

***

### LAbilityMain
plugin.getPlugin() 으로 불러올 수 있습니다.
#### gameManager
GameManager를 불러옵니다.
```lua
plugin.getPlugin().gameManager
```

***

### LAPlayer
#### getPlayer
Bukkit API의 플레이어를 불러옵니다.
```lua
local player = LAPlayer:getPlayer()
```

#### getAbility
플레이어가 보유한 능력 리스트를 불러옵니다.
```lua
local abilities = LAPlayer:getAbility()
```

#### getVariableMap
플레이어가 보유한 변수 맵을 불러옵니다.
```lua
local variables = LAPlayer:getVariableMap()
```

#### getVariable(Key)
플레이어의 변수를 가져옵니다. 없다면 null을 반환합니다.

인자 값
1. 변수 Key
```lua
local cost = player:getVariable("HS001-cost")
```

#### setVariable(Key, Value)
플레이어의 변수 값을 설정합니다. 없다면 새로 만듭니다.

인자 값
1. 변수 Key
2. 변수 Value
```lua
local cost = player:setVariable("HS001-cost", 0)
```

#### addVariable(Key, Value)
플레이어의 변수를 생성합니다. 있다면 생성하지 않고 값을 설정합니다.

인자 값
1. 변수 Key
2. 변수 Value
```lua
local cost = player:addVariable("HS001-cost", 0)
```

#### removeVariable()
플레이어의 변수를 생성합니다. 있다면 생성하지 않고 값을 설정합니다.

인자 값
1. 변수 Key
```lua
local cost = player:removeVariable("HS001-cost")
```

#### changeAbility(abilities)
플레이어의 능력을 통째로 변경합니다.
대개 다른 플레이어와 능력이 교체될 때 사용 됩니다.

인자 값
1. 능력 리스트
```lua
player:changeAbility(otherPlayer:getAbility())
```

***

### LARule
#### ruleID
룰 ID 입니다.
```lua
rule.abilityID
```

#### ruleName
룰 이름 입니다.
```lua
rule.ruleName
```

#### ruleDesc
룰 설명 입니다.
```lua
rule.ruleDesc
```

#### sync(useSync) : v0.8 부터 사용 가능합니다.
룰 스크립트를 실시간으로 리로드할 지 결정합니다.\
Init 함수에서 사용해주세요.

sync 사용 시 장점 : 실시간으로 능력의 값, 이펙트 등 스크립트 자체를 플러그인 리로드 없이 수정 및 적용 가능\
sync 사용 시 단점 : 수시로 스크립트를 리로드 하기 때문에 Lua 스크립트에서 변수 사용 불가능 (LAPlayer의 변수 시스템을 사용해야 함)\
sync 미사용 시 장점 : Lua 스크립트의 변수를 사용할 수 있음\
sync 미사용 시 단점 : 스크립트 수정 시 플러그인을 리로드 해야 새로운 스크립트가 적용됨\

인자 값
1. 실시간 리로드 여부
```lu
rule.sync(true)
```
