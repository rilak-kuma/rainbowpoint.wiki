**Get-ChildItem 명령을 사용한다.**  
CMD의 ren(rename, move) 등 조합으로 사용하면 자릿수 지정이 안되어 잘리는 문제가 발생한다.  
_자리수가 같으면 간단히 cmd에서 명령어를 사용해도 된다._

***

* Get-ChildItem es*.jpg | Rename-Item -NewName { $_.Name -replace 'est', 'EST' }

