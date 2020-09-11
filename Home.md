English Wiki is not available!

# BackOn

탈옥된 iOS를 백업하고 복원하는 툴입니다. 백업, 복원 범위는 아래와 같습니다.

>- Cydia 소스, 패키지 백업 & 복원 (deb 파일을 백업하는 형식이 아니라, 설치된 패키지 목록을 백업해서 그 목록에 있는 걸 인터넷으로 받아서 설치하는 방식입니다.)

>- Library (/var/mobile/Library) : 상당히 많은 데이터를 포함합니다. 문자, 홈 화면 아이콘 배열, 배경화면, 트윅 설정, 등등...

BackOn으로 백업 & 복원할 수 없는 데이터는 아래와 같습니다. 구현이 복잡하고 작동 확률도 낮아서 안 넣은 기능들입니다.

>- 음악

>- App (.app/.ipa 등) 및 App 데이터 (작업 중)

>- 사진

>- 등등...

장점은 아래와 같습니다.

>- iOS 3~8을 지원. (제가 가지고 있는 테스트 기기는 iOS 4.2.1, 9.0.2인데, 4.2.1은 잘 되는데 9.0.2는 Cydia 소스 복원에 문제가 있네요.)

>- 무료.

>- xBackup의 백업을 BackOn에서 복원하는 기능. (자세한 건 [복원 방법 (링크)](https://github.com/pookjw/BackOn/wiki/복원-방법)을 참고해 주세요.)

BackOn 프리웨어이며, 코드를 따로 수정해서 올리는 건 자유입니다. 다만 제작자 정보나 출처는 남기시길 바라며, **'TOOL_RELEASE'**를 unofficial로 바꾸시기 바랍니다.

발생하는 문제는 책임지지 않습니다.

제 이메일 주소는 kidjinwoo@me.com입니다.

---

# 글 읽는 순서

>- [BackOn 설치 방법 (링크)](https://github.com/pookjw/BackOn/wiki/BackOn-설치-방법)

>- [BackOn 실행 방법 (링크)](https://github.com/pookjw/BackOn/wiki/BackOn-실행-방법)

>- [BackOn 기본적인 사용법 (링크)](https://github.com/pookjw/BackOn/wiki/BackOn-기본적인-사용법)

>- [백업 방법 (링크)](https://github.com/pookjw/BackOn/wiki/백업-방법)

>- [복원 방법 (링크)](https://github.com/pookjw/BackOn/wiki/복원-방법)

기타 자료

>- [알려진 BackOn의 버그 - GitHub Issues (링크)](https://github.com/pookjw/BackOn/issues)

>- [DevSettings 실행 방법 (링크)](https://github.com/pookjw/BackOn/wiki/DevSettings-실행-방법)

>- [alpha/beta 빌드 설치하는 방법 (링크)](https://github.com/pookjw/BackOn/wiki/alpha-beta-빌드-설치하는-방법)

>- [changelog (beta build) (링크)](https://github.com/pookjw/BackOn/blob/master/beta/changelog.md)

>- [changelog (stable build) (링크)](https://github.com/pookjw/BackOn/blob/master/stable/changelog.md)