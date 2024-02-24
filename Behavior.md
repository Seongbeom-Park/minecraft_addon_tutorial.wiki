# Behavior Pack JSON 파일
## [Addon - Manifest JSON](https://learn.microsoft.com/ko-kr/minecraft/creator/reference/content/addonsreference/examples/addonmanifest?view=minecraft-bedrock-stable)
매니페스트 파일에는 Minecraft가 팩을 식별하는 데 필요한 팩에 대한 모든 기본 정보가 포함되어 있습니다.
아래 표에는 매니페스트의 모든 구성 요소, 개별 속성 및 의미가 포함되어 있습니다.

### Properties
|Name|Description|
|---|---|
|format_version|매니페스트 파일에 사용되는 구문 버전입니다. 스킨 팩의 경우 1, 리소스, 동작 및 월드 팩의 경우 2일 수 있습니다.|
|header|팩의 이름, 설명, 공개되는 기타 기능에 관한 정보가 포함된 섹션입니다.|
|modules|가져오는 콘텐츠의 유형에 관한 정보가 포함된 섹션입니다.|
|dependencies|해당 `manifest.json` 파일이 작동하는 데 필요한 다른 팩에 대한 정의가 포함된 섹션입니다.|
|capabilities|Minecraft에서 활성화할 수 있는 선택적 기능이 포함된 섹션입니다.|
|metadata|작성자 및 라이선스 정보 등 파일에 대한 메타데이터가 포함된 섹션입니다.|

#### header