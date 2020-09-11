# alpha/beta 빌드 설치하는 방법

일단 특수한 목적이 없으면 alpha/beta 빌드는 받지 않는 걸 추천합니다. alpha 빌드는 **작동 테스트**를 거치지 않은 빌드이며, 업데이트가 상당히 잦습니다. beta 빌드는 **작동 테스트**를 거친 빌드인데 버그가 있습니다.

alpha 빌드의 소스코드는 [BackOn/alpha (링크)](https://github.com/pookjw/BackOn/tree/master/alpha)에 있습니다.

beta 빌드의 소스코드는 [BackOn/beta (링크)](https://github.com/pookjw/BackOn/tree/master/beta)에 있으며,

beta 빌드는 deb 파일을 배포합니다. (**아래 내용이 뭔 소린지 모르겠으면 그냥 이거 설치하시면 됩니다.** alpha 빌드는 제공을 안 합니다.) [BackOn/deb-beta (링크)](https://github.com/pookjw/BackOn/tree/master/deb-beta)

--

설치 방법은 일단 DevSettings를 실행하셔야 합니다. [DevSettings 실행 방법 (링크)](https://github.com/pookjw/BackOn/wiki/DevSettings-실행-방법)를 참고해 주세요.

![이미지](https://farm4.staticflickr.com/3723/19669690071_41867d6c2b_o.png)

여기서 **(8) UpdateBuildType**을 **alpha**나 **beta**로 설정하고, **(9) ForceInstallUpdate**를 **YES**로 변경한 뒤 **(16) Check update now.**를 실행하면 alpha/beta 빌드 설치가 진행됩니다.

stable 버전으로 되돌리고 싶으시다면 **(8) UpdateBuildType**을 **stable**로 설정하고 **(16) Check update now**을 실행하면 됩니다.