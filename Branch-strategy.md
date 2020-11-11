## Summary

브랜치 전략을 기반의 역할 부여와 기능 분할로 원활한 협업을 추구한다.

## Strategy

### Base

전략의 기반은 Git-flow 이다.

![Branch%20strategy%204bb55a509db44af399aae3de9dbed707/Untitled.png](Branch%20strategy%204bb55a509db44af399aae3de9dbed707/Untitled.png)

### Configuration

- Master

    수명이 무한한 안정적인 브랜치.

    Release 브랜치가 자신의 수명을 마감하였을 때 Master 브랜치에 병합된다.

- Develop

    수명이 무한한 변화하는 브랜치.

    릴리즈와 상관 없이 계속해서 업데이트 된다.

- Feature

    새로운 기능을 작업하는 브랜치로 Develop에서 분기함.

    작업을 마친 후 Develop에 병합된다.

- Release

    실제 출시할 브랜치.

    작업을 마친후 Develop, Master에 병합된다.

## Reference

[우린 Git-flow를 사용하고 있어요 - 우아한형제들 기술 블로그](https://woowabros.github.io/experience/2017/10/30/baemin-mobile-git-branch-strategy.html)