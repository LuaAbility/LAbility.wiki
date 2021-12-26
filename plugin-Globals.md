## plugin Globals
해당 문서에서는 plugin Globals의 사용법을 알려드립니다.
plugin Globals은 하위 함수들이 플러그인과 관련된 내용으로 구성되어있습니다.
```lua
plugin.{함수}(인자1, 인자2, 인자3, ...)
```

### require
require는 특정 lua 파일이 필요할 때 사용할 수 있습니다.\
만약 require에 해당되는 파일이 없을 경우에는 해당 스크립트가 로드되지 않습니다.
```lua
require("D:\test.lua")
```

### import
import는 Java, Bukkit API의 static class, Enum 등 instance 생성이 불가능한 클래스를 불러오는데 사용됩니다.
class 입력 인자에서 시작위치에 $를 입력하면, 자동으로 Bukkit API인 'org.bukkit'으로 변경됩니다.
class 입력 인자에서 중간에 $를 입력하면, 이전 클래스의 내부에 있는 클래스에 접근이 가능합니다.
```lua
local targetMaterial = import("$.Material").IRON_INGOT
```

### newInstance
newInstance는 Java, Bukkit API의 instance 생성이 가능한 클래스의 instance를 생성하는데 사용됩니다.
class 입력 인자에서 시작위치에 $를 입력하면, 자동으로 Bukkit API인 'org.bukkit'으로 변경됩니다.
class 입력 인자에서 중간에 $를 입력하면, 이전 클래스의 내부에 있는 클래스에 접근이 가능합니다.
class 입력 인자 다음에는 해당 class를 생성하는데 사용되는 인자값들을 table로 입력합니다.
```lua
local targetColor = import("$.Color").RED
local particleOption = newInstance("$.Particle$DustOptions", { targetColor, 1 })
```