![LAbility](https://user-images.githubusercontent.com/30228621/145702029-17ecfee6-6838-4405-91e3-2bdc88564e19.png)
### Contribute
LAbility 위키에 오신 것을 환영합니다!\
본 위키에서는 LAbility의 Lua 스크립트 작성법을 알려드립니다.

### Lua란?
Lua는 1993년에 개발된 프로그래밍 언어로 매우 가볍게 제작된 인터프리터형 스크립트 언어입니다.\
쉽고 깔끔한 문법으로 배우기 간단하여 C나 Python 등 프로그래밍 언어를 알고계신다면 더욱 쉽게 작업하실 수 있습니다.

해당 언어는 Python과 비슷하게, 업데이트 과정 중 5.3 이전 버전과 이후 버전으로 나누어졌습니다.\
해당 플러그인에서는 5.2.x의 문법을 기준으로 작성되니, 참고해주세요.

본 위키에서는 문법적 특징만 알려드립니다.\
더 자세한 내용은 [Lua Documentation](https://www.lua.org/docs.html), [Programming in Lua](https://www.lua.org/pil/1.html)을 참고해주세요.

#### 문법적 특징
Lua는 다음과 같은 문법적 특징을 지닙니다.
* Lua에서는 null이 아닌 nil을 사용합니다.
* Lua의 자료형은 다음과 같습니다.
  * nil : null입니다. (빈 데이터)
  * boolean : true/false의 참/거짓 값입니다.
    * nil과 false를 제외한 모든 값은 이 자료형에서 true가 됩니다. (0도 포함됩니다.)
  * number : 모든 종류의 숫자입니다. (정수, 실수 등...)
  * string : 문자열입니다. "(내용)"으로 생성가능합니다.
  * function : Lua의 함수입니다. function (변수1, 변수2, 변수3, ...) { 코드 내용 } end 을 통해 람다식 생성도 가능합니다.
  * table : 배열입니다. { 값1, 값2, 값3, ... } 을 통해 생성 가능하며, 값으로 table을 포함한 모든 자료형을 넣을 수 있습니다.
  * userdata : 위의 자료형으로 정의되지 않는 값은 해당 자료형이 됩니다. (플레이어, 능력, 아이템 등...)
  * thread : 스레디입니다. 다만, 실제로는 다른 언어의 Coroutine과 같은 기능을 합니다.
* ==의 반대연산자는 ~=로 사용합니다. (!=, <>이 아닙니다.)
* 논리연산자인 !, &&, ||는 not, and, or로 사용합니다.
* bitwise(&, |, ~, <<, >>)는 5.3 버전부터 추가 되었으므로, 해당 플러그인에서는 사용이 불가능합니다.
* ^는 제곱 (pow)로 사용됩니다.
* A+=B와 같은 할당 연산자는 존재하지 않습니다. 따라서, A = A+B와 같이 사용해야합니다.
* 문자열을 합칠 떄는 .. 를 사용합니다. + 를 사용하지 않습니다. (예시 : "안녕하세요!" .. "MINUTE입니다.")
* 삼항 조건문이 없습니다.
* static 또는 global의 하위항목은 '.'으로 불러오며, 일반 userdata의 하위항목은 ':'를 사용하여 불러옵니다.

### 전용 함수
본 플러그인에서만 사용가능한 함수들이 존재합니다.\
함수의 globals는 다음과 같습니다.
* plugin : 플러그인과 관련된 함수들이 존재합니다.
* logger : 로깅과 관련된 함수들이 존재합니다.
* util : 스크립트를 작성하는데 도움되는 함수들이 존재합니다.
* game : 게임과 관련된 함수들이 존재합니다.
* import : Java / Bukkit API 클래스를 불러오는데 사용됩니다. static class나 Enum의 경우 대개 해당 글로벌로 불러옵니다.
* newInstance : Java / Bukkit API 클래스의 오브젝트를 생성하는데 사용됩니다.
* require : 특정 lua파일이 팔요할 때 사용합니다.

함수들과 globals의 사용법은 다른 문서에서 확인 가능합니다.\
Bukkit API를 확인하고 싶으신 경우, [Bukkit API](https://hub.spigotmc.org/javadocs/bukkit/index.html)를 참조해주세요.

### How to make ability
LAbility에서 능력을 추가하기 위해서는 최소한 2가지의 파일이 필요합니다.
#### data.yml
```yaml
id: 'LA-001' #ID를 입력합니다. 플러그인 내에서 해당 ID로 능력을 구분하니 ID가 다른 능력과 겹치지 않도록 해주세요.
type: '테스트' #능력의 타입을 정합니다.
name: '테스트 데이터' #능력의 이름을 정합니다.
rank: 'A' #능력의 랭크를 정합니다.
description: | 
    테스트 데이터입니다.
    자신에게 재생 2 효과를 무한정으로 부여합니다.
#능력의 설명을 입력합니다.
#능력의 설명은 | 문자 다음 줄에서 입력할 수 있습니다.
#이 때, 반드시 개행이 이루어져야 합니다.
#작성이 어렵다면 YML 에디터를 사용해주세요.
```
data.yml 파일은 능력의 이름, 설명 등 기본적인 내용이 입력되는 파일입니다.\
만약 id에 'HIDDEN'이 포함될 경우, 능력 추첨에서 제외됩니다.\
만약 항목이 하나라도 입력되지 않으면, 능력이 로드되지 않습니다.

#### main.lua
 - 20 틱의 재생 2 효과 부여 (반복 딜레이: 20 틱)
```lua
function main(abilityData)
  local effect = import("$.potion.PotionEffectType")
  plugin.addPassiveScript(abilityData, 20, function(p)
    p:addPotionEffect(newInstance("$.potion.PotionEffect", {effect.REGENERATION, 20, 1}))
  end)
end
```

 - 플레이어 타격 시 자신에게 100 틱의 재생 2 효과 부여 (재발동 대기시간: 500 틱)
```lua
function main(abilityData)
  local effect = import("$.potion.PotionEffectType")
  plugin.registerEvent(abilityData, "EntityDamageByEntityEvent", 500, function(a, e)
    if e:getDamager():getType():toString() == "PLAYER" then
      if game.checkCooldown(e:getDamager(), a, 0) then
        e:getDamager():addPotionEffect(newInstance("$.potion.PotionEffect", {effect.REGENERATION, 100, 1}))
      end
    end
  end)
end
```
main.lua 파일은 능력을 구현하는 파일입니다.\
Lua(루아) 언어를 통해 구현이 가능하며, 파일에는 **main(abilityData)** 함수가 무조건 존재해야합니다.\
Lua의 추가 API는 1순위는 본 위키를 기반으로 작성되며, 2순위는 Lukkit ( Docs : https://docs.lukkit.net/ )을 기반으로 작성됩니다.

### How to make rule
LAbility에서 룰을 생성하기 위해서는 최소한 1개의 파일이 필요합니다.
#### rule.lua
 - 플레이어 타격 시 자신에게 100 틱의 재생 2 효과 부여 (재발동 대기시간: 500 틱)
```lua
function rule()
  local material = import("$.Material") -- 건들면 안됨!
  
  plugin.raffleAbilityOption(true) -- 시작 시 능력을 추첨할 지 결정합니다.
  plugin.skipYesOrNoOption(true) -- 플레이어에게 능력 재설정을 가능하게 할 것인지 정합니다.
  plugin.abilityAmountOption(1, false) -- 능력의 추첨 옵션입니다. 숫자로 능력의 추첨 개수를 정하고, true/false로 다른 플레이어와 능력이 중복될 수 있는지를 정합니다. 같은 플레이어에게는 중복된 능력이 적용되지 않습니다.
  plugin.abilityItemOption(false, material.IRON_INGOT) -- 능력 발동 아이템 옵션입니다. true/false로 모든 능력의 발동 아이템을 통일 할 것인지 정하고, Material을 통해 통일할 아이템을 설정합니다.
  plugin.abilityCheckOption(true) -- 능력 확인 옵션입니다. 플레이어가 자신의 능력을 확인할 수 있는 지 정합니다.
  plugin.cooldownMultiplyOption(1.0) -- 능력 쿨타임 옵션입니다. 해당 값만큼 쿨타임 값에 곱해져 적용됩니다. (예: 0.5일 경우 쿨타임이 기본 쿨타임의 50%, 2.0일 경우 쿨타임이 기본 쿨타임의 200%)
  
  -- 사망 시 탈락
  plugin.registerRuleEvent("PlayerDeathEvent", function(e)
    if e:getEntity():getType():toString() == "PLAYER" then
      local isPlayer = game.getPlayerAbility(e:getEntity())
      if isPlayer ~= nil then
        game.eliminatePlayer(e:getEntity())
        e:getEntity():getWorld():strikeLightningEffect(e:getEntity():getLocation())
        game.broadcastMessage("§4[§cLAbility§4] §c" .. e:getEntity():getName() .. "님이 탈락하셨습니다.")
        game.sendMessage(e:getEntity(), "§4[§cLAbility§4] §c사망으로 인해 탈락하셨습니다.")
        
        local players = util.getTableFromList(game.getPlayers())
        if #players == 1 then
          game.broadcastMessage("§6[§eLAbility§6] §e게임이 종료되었습니다.")
          game.broadcastMessage("§6[§eLAbility§6] §e" .. players[1]:getPlayer():getName() .. "님이 우승하셨습니다!")
          game.endGame()
        elseif #players < 1 then
          game.broadcastMessage("§6[§eLAbility§6] §e게임이 종료되었습니다.")
          game.broadcastMessage("§6[§eLAbility§6] §e우승자가 없습니다.")
          game.endGame()
        end
      end
    end
  end)
end
```
rule.lua 파일은 룰을 구현하는 파일입니다.\
Lua(루아) 언어를 통해 구현이 가능하며, 파일에는 **rule()** 함수가 무조건 존재해야합니다.\
Lua의 추가 API는 1순위는 본 위키를 기반으로 작성되며, 2순위는 Lukkit ( Docs : https://docs.lukkit.net/ )을 기반으로 작성됩니다.

