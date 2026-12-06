---
title: "Common UI에서 InputConfig가 적용되지 않는 문제"
slug: unreal-common-ui-input-config
description: "Common UI 위젯의 InputConfig가 적용되지 않아 인게임 클릭이 간헐적으로 인식되지 않은 문제의 원인과 해결 방법을 정리했습니다."
writer: Langerak
date: 2026-12-06 00:00:00 +0800
categories: [Game Engine, Unreal]
tags: [Unreal, Trouble Shooting]
pin: false
math: true
mermaid: true
published: true
---

### 문제

---

메인 메뉴 위젯에는 다음 InputConfig를 적용했다.

```c++
virtual TOptional<FUIInputConfig> GetDesiredInputConfig() const override
{
  return FUIInputConfig(ECommonInputMode::Menu, EMouseCaptureMode::NoCapture, EMouseLockMode::LockOnCapture, false);
}	
```

인게임 위젯에는 다음 InputConfig를 적용했다.

```c++
virtual TOptional<FUIInputConfig> GetDesiredInputConfig() const override
{
  return FUIInputConfig(ECommonInputMode::Game, EMouseCaptureMode::CapturePermanently_IncludingInitialMouseDown, EMouseLockMode::LockAlways, true);
}	
```

의도대로라면 메인 메뉴에서는 UI를 클릭할 수 있고, 인게임에서는 마우스가 잠기고 UI를 클릭할 수 없어야 한다.

실제로 플레이해 보니 메인 메뉴에서는 의도대로 동작했지만, 인게임에서는 마우스 클릭이 간헐적으로 게임에 전달되지
않았다. 클릭 3번 중 1번 정도만 인식되었다. 콘솔에서 `ShowDebug EnhancedInput`으로 확인해도 같은 비율로만 입력이
들어왔다. 게임 코드가 입력을 잘못 처리한 것이 아니라, 입력이 Enhanced Input에 닿기 전에 막히고 있었다.

<br/>

### 원인

---

원인은 인게임의 `UCommonActivatableWidget`이 활성화되지 않은 것, 즉 `ActivateWidget` 함수가 호출되지 않은 것이었다.

메인 메뉴에서는 `UCommonActivatableWidgetStack`으로 `UCommonActivatableWidget`을 관리했다. 인게임에서는 큰 UI 전환이
없어서 HUD에서 `UCommonActivatableWidget`을 바로 생성했다.

`ActivateWidget()`은 두 경우에 호출된다. 
1. `bAutoActivate` 옵션이 켜져 있으면 `NativeConstruct()`에서 호출된다. `bAutoActivate`의 기본값은 `false`이다. 
2. `UCommonActivatableWidgetStack`에 위젯이 추가될 때 자동으로 호출된다.

메인 메뉴 위젯과 인게임 위젯 모두 `bAutoActivate`가 `false`였고, 메인 메뉴 위젯은 `UCommonActivatableWidgetStack`에
추가되면서 `ActivateWidget`이 호출되었지만, 인게임 위젯은 스택에 추가되지 않았으므로 호출되지 않았다.

인게임 위젯이 활성화되지 않았으므로 인게임 InputConfig는 한 번도 적용되지 않았고, 메인 메뉴에서 적용한 `Menu`
모드가 그대로 남아 있었다. CommonUI는 `Menu` 모드에서 게임으로 가는 키와 마우스 버튼 입력을 막는다. 예외는 게임
뷰포트가 마우스를 캡처하고 있을 때뿐이다(`UCommonUIActionRouterBase::CanProcessNormalGameInput`). 그래서 클릭은
뷰포트가 마우스를 캡처하고 있던 순간에만 게임에 전달되었고, 나머지는 막혔다.

콘솔에서 `CommonUI.DumpInputConfig` 명령을 쓰면 현재 적용된 InputConfig를 확인할 수 있다.

<br/>

### 해결

---

인게임 위젯도 `UCommonActivatableWidgetStack`에 추가하거나, `bAutoActivate` 옵션을 `true`로 바꾸면 된다.

<br/>
