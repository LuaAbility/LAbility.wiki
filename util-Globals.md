해당 문서에서는 util Globals의 사용법을 알려드립니다.
util Globals은 하위 함수들이 스크립트 작성에 도움이 되는 내용으로 구성되어있습니다.
```lua
util.{함수}(인자1, 인자2, 인자3, ...)
```

### getTableFromList / getTableFromArray / getTableFromMap
getTableFrom*는 Java의 Collection을 Lua의 Table로 변환해줍니다.\

인자 값
1. 변환할 Java Collection instance
```lua
players = util.getTableFromList(game.getPlayers())
```

### runLater
runLater는 해당 시간 이후에 LuaFunction을 실행합니다.\

인자 값
1. 실행할 함수
2. 대기 시간 (단위 : 1/20초)
```lua
local cowBlindness = false
util.runLater(function() cowBlindness = false end, 100)
```

### getBukkitRunnable
getBukkitRunnable는 LuaFunction을 BukkitRunnable로 실행합니다.\
```lua
local cowBlindness = false
util.getBukkitRunnable(function() cowBlindness = false end)
```

### cast
cast는 instance를 다른 class로 re-cast합니다.

인자 값
1. 클래스 이름
2. 대상 instance
```lua
util.cast("org.bukkit.entity.Entity", player)
```

### hasClass
hasClass는 instance가 해당 class인지 확인합니다.

인자 값
1. 클래스 이름
2. 대상 instance
```lua
util.hasClass("org.bukkit.entity.Entity", player)
```

