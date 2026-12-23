---
title: "Github 러너 오류"
description: "Github mac os 러너 오류"
date: "2026-12-23 11:00:00 +0900"
last_modified_at: "2026-12-23 11:00:00 +0900"
categories: 
  - Server/
tags: [SERVER, GITHUB, MAC]
author: movingwoo
---
> #### 깃헙이 아파요  
---  
  
정말로 굉장히 바쁜 나날을 살고 있다가 오랜만에 깃헙 잔디심기에 돌입했다.  
그러던 어느날 아침 메일로 깃헙 오류가 날아오기 시작한다.  
  
![img01](/assets/images/posts/Server/2026-12-23-Github Runner Error/img01.webp){: width="40%"}  
  
정말 테스트 오류가 난거라면 차라리 다행인데 여러 레포에서 일괄 서버에러가 발생한다.  
공통점이 있다면 macos 테스트에서 발생했다.  
  
![img02](/assets/images/posts/Server/2026-12-23-Github Runner Error/img02.webp){: width="60%"}  
  
필수 검사가 실패하니 머지도 불가능한 상황.  
이게 무슨일이람?  
  
> #### 분석  
---  
  
##### 1. github status  
  
![img03](/assets/images/posts/Server/2026-12-23-Github Runner Error/img03.webp){: width="70%"}  
  
문제가 github에 있는 것 같으니 당연히 {% include colored_text.html color="orange" text="**github status**" %}를 먼저 확인한다.  
아쉽게도 {% include colored_text.html color="green" text="**올-그린**" %}이다.  
뭔가 광범위한 깃헙의 장애는 아닌데 작업은 죄다 실패하는 이상한 상황이다.  
  
##### 2. 담당자의 말  
  
그렇게 원인을 알 수 없어 구글링 중 github actions 관련 issue에서 담당자의 답변을 발견한다.  
  
![img04](/assets/images/posts/Server/2026-12-23-Github Runner Error/img04.webp){: width="70%"}  
  
순수히 {% include colored_text.html color="orange" text="**사용 가능한 장비가 없다**" %}고 한다.  
러너 용량이 없는게 문제다.  
진짜 그냥 서비스는 문제 없는데 돌릴 러너가 없다고?  
  
![img05](/assets/images/posts/Server/2026-12-23-Github Runner Error/img05.webp){: width="70%"}  
  
다른 코멘트에서도 같은 유형의 답변을 확인 가능하다.  
{% include colored_text.html color="orange" text="**사용량이 많이 증가해서 mac 러너 대기시간이 길어지고 있다**" %}고 한다.  
  
이를 위해 mac 용량을 늘릴 예정인데...  
이것이 {% include colored_text.html color="orange" text="**내년 1월에서 2월 사이로 예정**" %}되어있다.  
  
![img06](/assets/images/posts/Server/2026-12-23-Github Runner Error/img06.webp){: width="70%"}  
  
예상보다 성장률이 높았다는 이야기도 해준다.  
이렇게 솔직하게 이야기해주니 그런갑다 하긴하는데...  
  
##### 3. 정리  
  
{% include colored_text.html color="orange" text="**러너가 부족해서 15분동안 워크플로가 대기**" %} 중이었다.  
{% include colored_text.html color="orange" text="**15분이 지나면 대기 중인 작업은 자동 취소**" %}된다.  
이때 fail 오류가 메일로 날아온 것이다.  
  
장비 증설은 추후 예정이므로 사용자는 작업을 다시 요청해야한다.  
하지만 {% include colored_text.html color="red" text="**re-run을 통해 러너를 확보할 수 있다는 보장은 없다!**" %}  
  
> #### 해결 방안  
---  
  
그렇다면 내가 뭘 할 수 있지?  
  
첫번째는 무한 재시작이다.  
재시작 하다보면 mac 장비를 할당받아서 성공할 수도 있다.  
  
![img07](/assets/images/posts/Server/2026-12-23-Github Runner Error/img07.webp){: width="40%"}  
  
실제로 PR 3개를 다시 돌려보니 2개는 성공한 모습이다.  
  
두번째 방안은 검증 로직을 수정하는 것.  
macos 검사를 릴리즈 직전으로 미루거나 macos 검사를 빼두는 것으로 우회하는 것이다.  
이건 좀 짜쳐서 하기 싫다.  
  
세번째는 뭐...  
셧다운하고 내년에 해결될 때까지 기다리기다.  
연말 휴가나 갔다오자.  
  
> #### 마무리  
---  
  
장비가 실제로 부족하다는데 내가 뭘 어쩔 수 있을까.  
안되는 건 안되는거고 어쩔 수 없다.  
하지만 가장 찝찝한 부분은 github status에 초록불이 켜진 것이다.  
이게 정말 정상적인 서비스라 볼 수 있을까?  
서비스가 정상적인데 사용자의 작업은 실패하는데 왜 정상이라고 주장하는지 모르겠다.  
  
최근에 github을 이탈하는 case를 많이 보았다.  
그들의 기분을 조금은 이해할 수 있겠다.  