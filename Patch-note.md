# Patch note

**List**
- [Version 1.0.3 - Released in 20201203](#version-103)
- [Version 1.0.2 - Released in 20201201](#version-102)
- [Version 1.0.1 - Released in 20201130](#version-101)

## Version 1.0.3

### Player  
*Fix*
- Fix slash detection when slash is continuously performed (Slash를 연속으로 했을 때 Slash 판정이 제대로 적용되지 않던 현상 수정)
- Fix slash detection was not applied properly when the slash was used in the left and right direction (Slash를 좌우 방향으로 썼을 때 판정이 제대로 적용되지 않던 현상 수정)

## Version 1.0.2

### System
*Update*
- Improved game start button intuitiveness after intro (Intro 이후 게임 시작 버튼 직관성 향상)
- CameraFX(Zoom, Shake) On/Off toggle added (CameraFX(Zoom, Shake) On/Off 토글 추가)
- The cursor does not go out of the screen when playing in window mode (창모드로 플레이 시 화면 밖으로 커서 나가지 않음)

### Player  
*Fix*
- Fixed the issue that the slash distance becomes longer when slash is continuously performed (Slash를 연속으로 했을 때 Slash 거리가 길어지는 현상을 수정)
- Fixed the issue that the reduced camera size did not return to the original (Slash를 연속으로 했을 때 줄어든 카메라 사이즈가 원래대로 돌아오지 않는 현상을 수정)

## Version 1.0.1

### System
*Update*
- Full screen / Window mode (전체 화면 / 창모드 변경)
- Resolution (해상도 변경)
- Volume (볼륨 조절)
- Restart hot key(R) (게임 바로 시작 단축키(R) 추가)
- Intro skip hot key(Enter) (인트로 스킵 단축키 추가)

### Player  
*Update*
- Reduced time to reach maximum speed (최대 속도에 도달하기까지 시간 감소)
- Reduced time to reach minimum speed (최소 속도에 도달하기까지 시간 감소)
- Increased wall jump responsiveness (벽 점프 반응성 향상)

*Fix*
- Fixed a bug through walls (벽을 뚫는 버그 수정)
- Fixed a bug the death motion was output in reverse (죽음 모션이 반대로 출력되던 현상 수정)

### Map 
*Fix*
- Corrected the timing of the first death line (최초 사망 판정선이 등장하는 타이밍 수정)

### Enemy
*Update*
- Now laser destroys when the hits the ground (이제 레이저가 땅에 맞았을 때 파괴됨)
- Improve laser visibility (레이저의 가시성을 향상)