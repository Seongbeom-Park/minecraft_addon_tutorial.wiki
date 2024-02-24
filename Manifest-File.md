# [Addon - Manifest JSON](https://learn.microsoft.com/ko-kr/minecraft/creator/reference/content/addonsreference/examples/addonmanifest?view=minecraft-bedrock-stable)
매니페스트 파일에는 Minecraft가 팩을 식별하는 데 필요한 팩에 대한 모든 기본 정보가 포함되어 있습니다.
아래 표에는 매니페스트의 모든 구성 요소, 개별 속성 및 의미가 포함되어 있습니다.

## Properties
|Name|Description|
|---|---|
|format_version|매니페스트 파일에 사용되는 구문 버전입니다. 스킨 팩의 경우 1, 리소스, 동작 및 월드 팩의 경우 2일 수 있습니다.|
|header|팩의 이름, 설명, 공개되는 기타 기능에 관한 정보가 포함된 섹션입니다.|
|modules|가져오는 콘텐츠의 유형에 관한 정보가 포함된 섹션입니다.|
|dependencies|해당 `manifest.json` 파일이 작동하는 데 필요한 다른 팩에 대한 정의가 포함된 섹션입니다.|
|capabilities|Minecraft에서 활성화할 수 있는 선택적 기능이 포함된 섹션입니다.|
|metadata|작성자 및 라이선스 정보 등 파일에 대한 메타데이터가 포함된 섹션입니다.|

### header

## Examples
<details>
  <summary>
    <h3>
      Behavior Pack
    </h3>
  </summary>

```json
{
    "format_version": 1,
    "header": {
        "description": "Example vanilla behavior pack",
        "name": "Vanilla Behavior Pack",
        "uuid": "ee649bcf-256c-4013-9068-6a802b89d756",
        "version": [1, 0, 0],
        "min_engine_version": [1, 16, 0]
    },
    "modules": [
        {
            "description": "Example behavior pack module",
            "type": "data",
            "uuid": "fa6e90c8-c925-460f-8155-c8a60b753caa",
            "version": [1, 0, 0]
        },
        {
            "description": "Example client scripts module",
            "type": "client_data",
            "uuid": "c05a992e-482a-455f-898c-58bbb4975e47",
            "version": [1, 0, 0]
        }
    ],
    "dependencies": [
        {
            "uuid": "66c6e9a8-3093-462a-9c36-dbb052165822",
            "version": [1, 0, 0]
        }
    ],
    "metadata": {
        "authors": ["exampleAuthor"],
        "license": "MIT",
        "url": "http://www.exampleurl.com",
        "generated_with": {
            "example_tool": ["1.0.0", "1.1.0"]
        }
    }
}
```
</details>

<details>
  <summary>
    <h3>
      Resource Pack
    </h3>
  </summary>

```json
{
    "format_version": 1,
    "header": {
        "description": "Example vanilla resource pack",
        "name": "Vanilla Resource Pack",
        "uuid": "66c6e9a8-3093-462a-9c36-dbb052165822",
        "version": [1, 0, 0],
        "min_engine_version": [1, 2, 6],
        "vanilla": [1, 12, 0]
    },
    "modules": [
        {
            "description": "Example vanilla resource pack",
            "type": "resources",
            "uuid": "743f6949-53be-44b6-b326-398005028819",
            "version": [1, 0, 0]
        }
    ]
}
```
</details>
