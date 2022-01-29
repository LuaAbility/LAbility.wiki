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

#### requireDataPack
requireDataPack는 게임에 필요한 리소스팩을 자동으로 불러올 떄 사용합니다.\
인자 값
1. 리소스팩 이름 (Key 형태로 저장되어, 중복된 이름의 리소스팩이 있을 경우 추가되지 않습니다.)
2. 리소스팩 URL (접속 시 바로 다운로드가 되어야 합니다.)
```lua
plugin.requireDataPack("HearthStone", "https://blog.kakaocdn.net/dn/sAeFO/btrrxXWPS5C/aODIDmfwRB3boWzAlG6Wo1/HearthStone.zip?attach=1&knm=tfile.zip")
```

***

### 룰/능력 관련
#### registerEvent
registerEvent는 능력의 주요 액티브 기능을 담당합니다.\
등록된 이벤트가 발생할 경우, 스크립트의 onEvent를 호출합니다.

인자 값
1. 해당 기능을 가질 능력 (대개 main에서 전달받습니다.)
2. 함수 ID
3. 발동되는 이벤트
4. 발동 후 재발동 대기시간 (단위 : 틱, 1/20초)
```lua
plugin.registerEvent(abilityData, "HS016-cancelGetItem", "EntityPickupItemEvent", 0)
```

#### registerRuleEvent
registerRuleEvent는 룰의 주요 기능을 담당합니다.\
등록된 이벤트가 발생할 경우, 스크립트의 onEvent를 호출합니다.

인자 값
1. 함수 ID
2. 발동되는 이벤트
```lua
plugin.registerRuleEvent("PlayerDeathEvent", "eliminate")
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

#### skipInformationOption
skipInformationOption는 능력 추첨 / 게임 시작 안내 등의 모든 시작과정을 스킵하고 게임을 시작할 것인지 정합니다.

인자 값
1. 시작과정 스킵 여부
```lua
plugin.skipInformationOption(false)
```

#### cooldownMultiplyOption
cooldownMultiplyOption는 능력 액티브 재사용 대기시간에 대한 옵션입니다.

인자 값
1. 재사용 대기시간 배율
```lua
plugin.cooldownMultiplyOption(1.0)
```

#### setResourcePackPort
setResourcePackPort는 리소스팩의 포트를 설정합니다.\
리소스팩을 유저들에게 지급할 때, 서버 컴퓨터가 웹 서버가 되기 때문에 **여기에 입력되는 포트는 서버컴퓨터에 해당 포트가 포트포워딩이 되어있어야 합니다.**

인자 값
1. 포트
```lua
plugin.setResourcePackPort(13365)
```
