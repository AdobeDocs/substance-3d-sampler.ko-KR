---
description: Substance 3D Sampler 버전 6.1의 릴리스 노트를 통해 새로운 기능, 개선 사항 및 워크플로우 개선 사항에 대해 알아보십시오.
title: 버전 6.1
hold: false
source-git-commit: 5d4bac88a555a8d46d2480d1d835e116c28645f4
workflow-type: tm+mt
source-wordcount: '1424'
ht-degree: 0%
---

# 버전 6.1

**Kooign amann**(Breton 레이어로 구성된 페이스트리)

![대체 텍스트](../../help/assets/Sampler_splash_large.jpg)

이 릴리스에서는 성능 모드를 도입하여 워크플로우가 느려질 수 있는 설정을 누구나 끌 수 있도록 하고, 하드웨어가 가벼운 사용자도 보호할 수 있도록 자동 안정성을 개선합니다.

주요 새로운 기능은 다음과 같습니다.

## 성능 모드

Sampler에서 더 빠르고 반응형 경험을 얻으십시오. 새로운 **성능 모드**&#x200B;에는 해상도 제한, 그림자, 변위 품질 및 경로 추적과 같이 작업 과정을 느리게 할 수 있는 모든 설정이 함께 사용됩니다. 성능과 응답성을 개선할 필요가 없는 기능을 끄십시오.

추가 정보 [*여기*](https://www.adobe.com/go/substance-3d-sampler-6.1-performance-mode_kr)

![](../assets/v6.1/6_1-Performance_Mode.png)

## 최소 사양 머신에 대한 지원 향상

하드웨어가 [최소 사양](../getting-started/system-requirements.md) 미만으로 떨어지면 이제 Sampler이 자동으로 조정되어 안정적으로 유지됩니다. 속도가 느려지거나 충돌을 일으킬 가능성이 높은 기능은 자동으로 꺼집니다.

추가 정보 [*여기*](https://www.adobe.com/go/substance-3d-sampler-6.1-low-specs-mode_kr)

![](../assets/v6.1/6_1-Checked.png)

## V6.1.1 릴리스 노트

*(릴리스: 2026년 12월 15일)*

**고정:**

* [3D 보기] 기본 제공 메시 수정
* [응용 프로그램] sbsar 내보내기 수정

## V6.1 릴리스 노트

*(릴리스: 2026년 12월 8일)*

**추가됨**

* &lbrack;3D 보기&rbrack; 세분화된 버전으로 내장 메시 업데이트
* &lbrack;Application&rbrack; 최소 하드웨어 요구 사항 경고를 보고하는 새로운 방법
* &lbrack;Captis&rbrack; 4각과 8각 중 하나를 선택하는 옵션을 추가합니다
* &lbrack;Captis&rbrack; 연결이 끊어진 Captis 장치 감지
* &lbrack;Captis&rbrack; 새로운 Captis 빠른 작업
* &lbrack;Content&rbrack; 자수 스타터 에셋 및 메시 에셋 업데이트
* &lbrack;Export&rbrack; 사용자에게 내보내기 실패를 올바로 보고합니다.
* &lbrack;Export&rbrack; Unreal Engine 4 내보내기 사전 설정 업데이트(Unreal Engine 5로 이름 변경)
* &lbrack;Performance&rbrack; 파일에서 에셋 생성이 이제 비동기적입니다.
* &lbrack;성능&rbrack; 주 스레드에서 작업자 스레드로 작업 로드 이동
* &lbrack;성능&rbrack; 새로운 성능 모드
* &lbrack;프로젝트 저장 실패 시 사용자에게 경고(&amp;r)
* &lbrack;Scripting&rbrack; 자산에 대한 새로운 generate_thumbnail 메서드 및 리소스에 대한 새로운 유형 속성
* &lbrack;스크립팅&rbrack; Python 모듈에서 파일에 3D 보기 스냅숏 렌더링
* &lbrack;UI&rbrack; 놓기 영역의 아무 곳이나 클릭하면 파일 대화 상자가 열립니다.
* &lbrack; 왼쪽 탐색 도구(equalize crop, tiling bar, 변환, repair, color..)에 대한 단축키.
* &lbrack;UI&rbrack; qt-spectrum을 업그레이드하여 최신 아이콘 가져오기

**고정**

* &lbrack;3D 보기&rbrack; 즉각적인 UV 오프셋 및 회전 수정, OpenPBR에 대한 일반 비율 제거
* &lbrack;3D 보기&rbrack; Linux에서 Hydra 뷰포트 렌더링 수정
* &lbrack;3D 보기&rbrack; 뷰포트가 삭제되는 동안 스테이지 편집이 수행되지 않도록 하여 충돌을 방지합니다
* &lbrack;3D 보기&rbrack; 표시된 에셋을 변경할 때 변위(Height) 정보를 올바르게 제거
* &lbrack;3D 보기&rbrack; 메시 삭제 시 문서를 올바르게 업데이트
* &lbrack;Analytics&rbrack; Analytics SDK 초기화 실패 시 충돌 방지
* &lbrack;Application&rbrack; 동적 필터 디버그 정보를 계산할 때 표면이 활성 상태로 유지되도록 합니다.
* &lbrack;Application&rbrack; 장면의 종료 시 충돌 수정
* &lbrack;Application&rbrack; 자산 데이터베이스 서비스가 종료되는 동안 자산을 삭제할 때 발생할 수 있는 충돌 수정
* &lbrack;Application&rbrack; Eclair 종료 리소스 및 생산자 수명 수정
* &lbrack;Application&rbrack; Qt 및 애플리케이션 종료 경로 강화
* &lbrack;Application&rbrack; RAM 및 VRAM 안전 마진으로 최소 사양 이하 감지 개선
* &lbrack;응용 프로그램&rbrack; 보류 중인 캐시 요청이 완료되는 동안 일괄 처리 렌더러를 활성 상태로 유지
* &lbrack;응용 프로그램&rbrack; 동시 Substance 프레임워크 액세스로 인한 충돌 방지
* &lbrack;Application&rbrack; 충돌이 노드에 액세스하기 전에 null이 아닌지 테스트하여 노드를 방지합니다.
* &lbrack;Application&rbrack; 빈 벡터의 첫 번째 요소에 액세스해서 발생하는 충돌 방지
* &lbrack;Application&rbrack; invalidateVisibleIfs에서 충돌 방지
* 데이터베이스 서비스가 종료되는 동안 에셋을 만들 때 충돌을 방지합니다(&lbrack;Application&rbrack;)
* &lbrack;Application&rbrack; 종료 시 경쟁 상태 방지
* &lbrack;Application&rbrack; 캐시 디버그 정보 스레드를 안전하게 만들어 충돌 방지
* &lbrack;Assets&rbrack; 올바른 잠금 뒤에서 리소스가 제대로 보호되는지 확인
* &lbrack;Assets&rbrack; 기본 스레드의 트리 컬렉션 모델 업데이트
* 수동 모드에서 강도 값이 있는 &lbrack;Captis&rbrack; 버그
* &lbrack;Captis&rbrack; 사용자가 백엔드에서 허용하는 것보다 큰 영역을 선택하지 못하도록 합니다.
* &lbrack;채널 설정&rbrack; ASM에서 SpecularColor의 이중 발생
* &lbrack;채널 설정&rbrack; 문자열에서 만든 사용 ID 수정
* &lbrack;내용&rbrack; Atlas Scatter 불투명도 문제
* &lbrack;Content&rbrack; 자수 필터에 금속 기능이 없습니다.
* &lbrack;Content&rbrack; 천공 필터 수정
* &lbrack;Content&rbrack; 스타일화 필터 범주 수정 및 리소스 패널의 일부 수정
* &lbrack;내용&rbrack; 채우기 필터 업데이트
* &lbrack;Creative Cloud&rbrack; Creative Cloud에서 3D 에셋에 대한 경로 수정
* &lbrack;Engine&rbrack; 작업이 취소된 동안 엔진 데이터에 액세스할 때 충돌 방지
* &lbrack;내보내기&rbrack; 구조의 트리가 null이 아닌지 확인하기 위한 방어 코드 추가
* &lbrack;SBS 생성 시 충돌을 방지하기 위한 내보내기&rbrack; 방어 코드
* &lbrack;Export&rbrack; 사용자 정의 사용을 엔진에 의해 알려진 경우에도 출력 가능
* &lbrack;내보내기&rbrack; 내보내기 사전 설정 수정
* &lbrack;내보내기&rbrack; 노멀 맵은 USD에서 raw로 내보내집니다.
* &lbrack;Export&rbrack; 사전 설정으로 내보낼 때 사용 대신 출력 레이블을 사용합니다.
* &lbrack;노출된 매개 변수&rbrack; 동적 필터에서 노출된 매개 변수 수정
* &lbrack;Exposed Parameters&rbrack; 이름 변경 시 노출된 매개 변수의 업데이트 수정
* &lbrack;Filters&rbrack; 모든 플랫폼에서 실행되는 모든 간에 동적 필터 수정 식별자가 동일한지 확인합니다.
* &lbrack;Filters&rbrack; 자동 타일링 맵 선택에서 지원되지 않는 사용 숨기기
* &lbrack;레이어&rbrack; 레이어 가시성을 변경하면 항상 구조가 다시 생성됩니다.
* 복제 스탬프를 특정 영역 위에 병합할 때 &lbrack;Layers&rbrack; 충돌
* &lbrack;Layers&rbrack; 이제 스택에 직접 생성기를 삽입하면 비틀기와 노드 이름이 올바르게 설정됩니다.
* &lbrack;Layers&rbrack; 칠이 있는 생성기를 삽입하면 피커에 텍스처가 제대로 표시됩니다
* &lbrack;Layers&rbrack; 그리는 동안 칠의 대상을 변경할 때 충돌 방지
* &lbrack;Layers&rbrack; 프로젝트 내의 재질을 전환할 때 속성 패널을 새로 고칩니다.
* &lbrack;Localization&rbrack; 중국어 문자 집합 규격을 GB로 수정합니다18030
* &lbrack;물리적 크기&rbrack; 물리적 크기가 비활성화된 경우 물리적 크기 조정 비활성화
* &lbrack;물리적 크기&rbrack; 채우는 동안 물리적 크기 및 입력 크기를 편집 가능한 상태로 유지
* 복제 스탬프에 페인팅한 후 저장할 때 &lbrack;Project&rbrack; 충돌
* &lbrack;프로젝트&rbrack; 세션 및 프로젝트 이름이 실제로 저장되는지 확인
* &lbrack;프로젝트&rbrack; 저장 중 편집이 발생할 때 프로젝트가 수정된 것으로 표시된 상태로 유지
* &lbrack;프로젝트&rbrack; 트리 저장 시 충돌 방지
* &lbrack;프로젝트&rbrack; 데이터베이스에서 손상된 프로젝트 복원 중
* &lbrack;빠른 작업&rbrack; 스택에 이미지가 없을 때 이미지 선택 팝업을 표시합니다.
* &lbrack;빠른 작업&rbrack; 빠른 작업 문제 해결; 빠른 작업을 취소해도 더 이상 빠른 시작이 닫히지 않습니다.
* &lbrack;빠른 작업&rbrack; 텍스처 가져오기에서 일부 채널을 사용하도록 설정하라는 메시지가 표시되며 활성화해서는 안 됩니다.
* &lbrack;빠른 작업&rbrack; 빠른 작업이 로드되지 않을 경우 충돌 방지
* &lbrack;빠른 작업&rbrack; 빠른 작업 콘텐츠 업데이트
* &lbrack;Rendering&rbrack; ASM 재질에 대한 combineNormalAndHeight 수정
* &lbrack;Rendering&rbrack; Vulkan이 있는 표시 가능한 텍스처의 사용 수정
* &lbrack;렌더링&rbrack; 고유 사용 출력이 변경되면 트리를 더티(dirty)로 표시
* &lbrack;렌더링&rbrack; 메시 전환 시 재질 값과 렌더링 설정 유지
* &lbrack;렌더링&rbrack; 정확한 참조 구조를 사용하여 계산할 트리 노드를 계산합니다
* &lbrack;Scripting&rbrack; render_scene에 텍스처 타일링 매개 변수를 적용합니다
* &lbrack;Scripting&rbrack; 내보내기 중 문제가 발생하면 실행하지 마십시오
* &lbrack;Scripting&rbrack; import_images()가 가져온 레이어를 반환하는지 확인
* &lbrack;스크립팅&rbrack; 이미지 자산 참조에 대한 이미지 변경 설정이 실패함
* &lbrack;Scripting&rbrack; 로그 패널에 Python 스크립트 오류 표시
* &lbrack;Scripting&rbrack; get_filters()가 동적 필터를 반환하지 않음
* &lbrack;Thumbnail&rbrack; 축소판 생성 시 잠재적인 충돌 수정
* &lbrack;Thumbnail&rbrack; 레이아웃이 변경되면 축소판 생성기를 다시 만듭니다.
* &lbrack;UI&rbrack; 자산을 변경하면 Height 비율을 슬라이더 최대 값으로 설정할 수 있습니다.
* &lbrack;UI&rbrack; 텍스처에서 그리면 텍스처 피커가 실시간으로 업데이트됩니다
* &lbrack;UI&rbrack; 최대화되지 않은 채 전체 화면 모드로 들어가는 것이 이제 전체 창을 채웁니다.
* &lbrack;UI&rbrack; Substance 매거진에 대한 끊어진 링크 수정
* &lbrack;UI&rbrack; 내보내기 팝업 여백 수정
* &lbrack;UI&rbrack; 섹션 제목 크기 수정
* &lbrack;UI&rbrack; 문자열의 오타 수정
* &lbrack;UI&rbrack; 이동 패널을 왼쪽 보조 화면으로 수정
* &lbrack;UI&rbrack; Linux 파일 대화 상자에서 이제 GTK 플러그인을 사용합니다.
* &lbrack;UI&rbrack; 클릭이 빠른 접근자를 통과하지 못하도록 방지
* &lbrack;UI&rbrack; 이모지 표시 시 충돌 방지
* &lbrack;UI&rbrack; .ssa 파일의 이름을 &#39;Adobe Substance 3D Sampler 보관&#39;(버전 또는 Beta 없음)으로 바꾸기
* &lbrack;UI&rbrack; 마우스 사용 시 깜박임 감속 복원
* &lbrack;UI&rbrack; &#39;새 재질 만들기&#39; 대화 상자의 작은 수정