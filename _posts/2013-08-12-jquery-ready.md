---
title: "jQuery에서 $(document).ready(function(){})와 $(function(){})"
date: 2013-08-12 14:04:49 +0900
---

jQuery에서 흔히 쓰는 $(document).ready(function() {}); 는 $(function(){ }); 와 같다.
[jQuery 공식 Docs에서도 위 2가지 표현 방법은 equivalent 하다고 한다.](http://api.jquery.com/ready/)
성능 최적화를 위한 자바스크립트 경량화를 위해서는 후자의 방식대로 표현해도 좋을 것 같다. (아마 별 차이는 안나겠지만) 하지만, 위 두 함수가 같다는 것을 모르는 사람들에게는 맥락이 부족하여 가독성이 떨어질 수 있으니 유의.
