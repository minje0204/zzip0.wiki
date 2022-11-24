## Git Branch

깃 전략

- main > dev > feature/BE/기능명, feature/FE/기능명
- Pascal 케이스

## Git Commit message

- 커밋 메시지는 `[지라 이슈] 태그값: 커밋 설명` 로 해주세요.
    - 태그 값
        
        feat : 새로운 기능에 대한 커밋
        fix : 버그 수정에 대한 커밋
        build : 빌드 관련 []파일 수정에 대한 커밋
        chore : 그 외 자잘한 수정에 대한 커밋
        ci : CI관련 설정 수정에 대한 커밋
        docs : 문서 수정에 대한 커밋
        style : 코드 스타일 혹은 포맷 등에 관한 커밋
        refactor :  코드 리팩토링에 대한 커밋
        test : 테스트 코드 수정에 대한 커밋
        
    
    <aside>
    💡 $ git commit -m fix: 검색할 때 돌려주는 데이터에 memberLink로 보내주기(유저가 작성한 Post찾을 때)
    
    </aside>
    
- **커밋 설명은 한글로 통일합니다!**

## Git Merge Request (PR)

- Template
    
    ```markdown
    ## 😀 제목
    
    PR 제목과 똑같이 작성 (태스크 이름)
    
    ## ⛅️ 내용
    
    > 이 PR의 작업 요약
    
    여기에 작성
    
    ## 🎸특이사항
    
    > 리뷰시 참고할만한 내용, 주의깊게 봐줬으면 하는 내용
    
    여기에 작성
    
    ## 🎸테스트
    
    > 어떻게 테스트 할 수 있을까요?
    
    ```
    
- 라벨링
    - FE
    - BE
    - style : 스타일 변경
    - feat : 새로운 기능개발
    - hotfix : 이슈 트러블 슈팅
    - Review: 코드리뷰가 필요한 PR
- MR을 보낼 경우 위 템플릿에 맞춰 작성
    - 빠지는 항목 없이 작성할 것
    - 테스트
        
        테스트 항목의 경우 아래 항목을 같이 작성해 줄 것.
        
        - 테스트 환경
        - 테스트에 필요한 더미 데이터