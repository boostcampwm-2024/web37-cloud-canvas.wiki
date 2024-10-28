# GitHub Wiki 사용법

[위키 사용 - GitHub Docs]

GitHub Wiki는 모든 리포지토리에 제공하는 문서 호스팅 서비스입니다.
다양한 형식을 사용할 수 있지만 주로 마크다운으로 작성하면 되고, html도 사용 가능합니다.

위키도 git으로 관리되는 리포지토리이기 때문에 일반적인 리포지토리와 거의 동일하게 사용 가능합니다.
차이점으로는 브랜치를 사용할 수 없습니다.
`master` 브랜치(기본값)만 사용할 수 있으며, 브랜치명을 바꿀 수 없습니다.

> 작성 팁:
>
> - [깃헙 마크다운 문법]
> - [이미지, 표, 토글]
> - [브라우저 에디터]

## 로컬에서 사용

오른쪽 아래의 주소로 clone하면 됩니다.

![git link](https://github.com/user-attachments/assets/b39e92d8-a5c5-4abc-b476-be9b19779c12)

> https://github.com/boostcampwm-2024/web37-cloudcanvas.wiki.git

일반 git 명령을 사용할 수 있고, 똑같이 `git add`, `git commit`, `git push`로 문서를 업로드합니다.

## 폴더 구조

폴더를 만들어서 문서를 정리할 수는 있습니다.
그러나 폴더는 아무 역할이 없습니다.
아무리 폴더를 많이 만들고 깊이 만들어도 모든 마크다운 파일이 루트 디렉토리에 있는 것과 같습니다.

## 링크

마크다운 문법으로 링크를 달 수도 있지만 위키 문법을 사용할 수 있습니다.

위키 문서를 링크할 때는 위키 문법이 훨씬 편합니다.
위키 문법은 파일 이름만 입력하면 자동으로 링크를 만들어줍니다.

외부 링크를 달아야 할 때는 마크다운 문법이 좋습니다.

- 마크다운: `[표시할 텍스트](실제 링크)`
- 위키: `[[표시할 텍스트|파일 이름]]`

위키 문법으로 링크를 달 때 주의할 점은 폴더 경로는 전부 무시됩니다.
링크할 파일명에서 확장자만 제거하고 적어주면 됩니다.

> 예를 들어, `React/state/how-to-use-useState.md`를 링크할 경우 `[[useState 사용법|how-to-use-useState]]`

## 특수 파일

`Home.md`, `_Sidebar.md`, `_Footer.md`는 예약된 파일명입니다.

### Home.md

위키 홈페이지입니다. 깃헙 리포지토리에서 Wiki 탭을 클릭했을 때 나옵니다.

### \_Sidebar.md

오른쪽에 나오는 사이드바입니다. 원하는 형식으로 커스터마이징할 수 있습니다.

![sidebar image](https://github.com/user-attachments/assets/5dc0b9f6-666c-4654-a38e-983639429514)

> 사이드바를 사용하지 않으면 모든 페이지가 계층 없이 나열되기 때문에 페이지가 많아지면 불편합니다.
>
> ![pages image](https://github.com/user-attachments/assets/cb51cfd1-d062-48b9-8c2a-a06350812812)

### \_Footer.md

모든 페이지 아랫부분에 나오는 푸터입니다.

![footer image](https://github.com/user-attachments/assets/751dc79f-aa91-4910-baf7-10e557426392)

[위키 사용 - GitHub Docs]: https://docs.github.com/ko/communities/documenting-your-project-with-wikis/about-wikis
[깃헙 마크다운 문법]: https://docs.github.com/ko/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax
[이미지, 표, 토글]: https://docs.github.com/ko/communities/documenting-your-project-with-wikis/about-wikis
[브라우저 에디터]: https://docs.github.com/ko/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/about-writing-and-formatting-on-github
