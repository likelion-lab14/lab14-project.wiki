### Git Commit Convention  
|Head|Body|Footer|  
|:---:|:---:|:---:|  
|[type]|Description|#Related Issue|

#### [type] 종류  
- `feat` : 새로운 기능 추가   
- `fix` : 버그 및 코드 내용 충돌 수정  
- `test` : 테스트 코드 작성 및 수정   
- `style` : 컴포넌트 스타일 및 테마 변경 등의 수정  
- `chore` : 화면 및 로직의 변화가 없는 작업(ex: 파일 구조 변경, 리팩토링)  
- `setting` : eslint, dependency, config 파일 등 수정  
- `docs` : README 파일 수정  
- `merge` : push 전 pull 받은 내용 merge 작업 및 로컬 내부에서 브랜치별 merging  

#### Description
- 커밋 메시지가 너무 길지 않아야 합니다.
- 짧고 직관적이되, 나머지 사항을 슬랙 또는 깃 이슈를 이용합시다.