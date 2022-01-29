해당 문서에서는 util Globals의 사용법을 알려드립니다.
util Globals은 하위 함수들이 스크립트 작성에 도움이 되는 내용으로 구성되어있습니다.
```lua
util.{함수}(인자1, 인자2, 인자3, ...)
```

### getTableFromList / getTableFromArray / getTableFromMap
getTableFrom*는 Java의 Collection을 Lua의 Table로 변환해줍니다.

인자 값
1. 변환할 Java Collection instance
```lua
players = util.getTableFromList(game.getPlayers())
```

### runLater
runLater는 해당 시간 이후에 LuaFunction을 실행합니다.

인자 값
1. 실행할 함수
2. 대기 시간 (단위 : 1/20초)
```lua
local cowBlindness = false
util.runLater(function() cowBlindness = false end, 100)
```

### cancelRunLater
cancelRunLater는 runLater를 취소시킬 수 있습니다.

인자 값
1. runLater에서 반환받은 Task ID
```lua
local cowBlindness = false
local taskID = util.runLater(function() cowBlindness = false end, 100)
util.cancelRunLater(taskID)
```

### cast
cast는 instance를 다른 class로 re-cast합니다.

인자 값
1. 클래스 이름
2. 대상 instance
```lua
util.cast("org.bukkit.entity.Entity", player)
```

### getClass
getClass는 Java 클래스를 받아옵니다.

인자 값
1. 클래스 이름
```lua
local entity = util.getClass("org.bukkit.entity.Entity")
```

### hasClass
hasClass는 instance가 해당 class인지 확인합니다.

인자 값
1. 클래스 이름
2. 대상 instance
```lua
util.hasClass("org.bukkit.entity.Entity", player)
```


### random
random은 Lua의 random 대신 사용하는 함수입니다.
사용 시 Java의 Random 클래스를 사용하여 랜덤값을 받아옵니다.

```lua
local doubleRandom = util.random() -- 0.0 ~ 1.0 중 랜덤값 반환
local intRandom = util.random(100) -- 1 ~ 100 중 랜덤값 반환
local doubleRandom = util.random(200, 500) -- 200 ~ 500 중 랜덤값 반환
```

### executeCommand
executeCommand는 Lua 스크립트에서 마인크래프트 커맨드를 사용하게 해주는 함수입니다.

인자 값
1. 입력할 커맨드 ("/"를 제외합니다. WorldEdit의 경우, "/"를 1개 만 입력해주세요.)
2. 커맨드 입력 타입 (1 - 플레이어가 관리자 권한으로 커맨드 실행 / 2 - 플레이어가 자신의 권한으로 커맨드 실행 / 그외[0, 3 ~] : 서버 콘솔에서 실행)
2. 커맨드를 실행하는 플레이어 (선택) 
```lua
util.executeCommand("give @a IRON_INGOT 64", 0)
```
