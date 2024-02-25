# [`manifest.json`](https://learn.microsoft.com/ko-kr/minecraft/creator/reference/content/addonsreference/examples/addonmanifest?view=minecraft-bedrock-stable)
매니페스트 파일에는 Minecraft가 팩을 식별하는 데 필요한 팩에 대한 모든 기본 정보가 포함되어 있습니다.
아래 표에는 매니페스트의 모든 구성 요소, 개별 속성 및 의미가 포함되어 있습니다.

## Properties

| Name| Description |
|:-----------|:-----------|
| format_version| 매니페스트 파일에 사용되는 구문 버전입니다. 스킨 팩의 경우 1, 리소스, 동작 및 월드 팩의 경우 2일 수 있습니다.|
| header| 팩의 이름, 설명, 공개되는 기타 기능에 관한 정보가 포함된 섹션입니다.|
| modules| 가져오는 콘텐츠의 유형에 관한 정보가 포함된 섹션입니다.|
| dependencies| 해당 `manifest.json` 파일이 작동하는 데 필요한 다른 팩에 대한 정의가 포함된 섹션입니다.|
| capabilities| Minecraft에서 활성화할 수 있는 선택적 기능이 포함된 섹션입니다.|
| metadata| 작성자 및 라이선스 정보 등 파일에 대한 메타데이터가 포함된 섹션입니다.|

### header

| Name| Type| Description |
|:-----------|:-----------|:-----------|
| allow_random_seed| Boolean| 이 옵션은 템플릿이 로드될 때마다 임의의 시드를 생성하고 플레이어가 새로운 세계를 만들기 전에 시드를 변경할 수 있도록 합니다.|
| base_game_version|Vector [a, b, c]| 월드 템플릿이 필요로하는 기본 게임 버전으로, [majorVersion, minorVersion, revision]으로 지정됩니다. 이 값을 통해 콘텐츠가 사용될 때 적용할 기본 게임 리소스 및 동작 팩의 버전을 결정합니다.|
| description| String| 팩에 대한 간략한 설명입니다. 게임 내 팩 이름 아래에 표시됩니다. 1~2줄로 유지하는 것이 좋습니다.|
| lock_template_options| Boolean| 이 옵션은 모든 월드 템플릿에 필요합니다. 이 옵션을 설정하면 플레이어가 월드의 옵션을 수정하지 못하게 됩니다.|
| min_engine_version| String| 이 팩이 작성된 게임의 최소 버전입니다. 리소스 및 동작 팩의 필수 필드입니다. 이는 게임에서 팩에 이전 버전과의 호환성이 필요한지 여부를 식별하는 데 도움이 됩니다. 팩을 만들 때는 항상 현재 사용 가능한 가장 높은 버전을 사용해야 합니다.|
| name| String| 이것은 Minecraft에 나타나는 팩의 이름입니다. 필수 입력란입니다.|
| uuid| String| 다른 팩과 구별하기 위해 사용되는 특수한 타입의 고유 식별자입니다. UUID는 xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx 형식으로 작성됩니다. 여기서 각 x는 16진수 값(0-9 또는 a-f)입니다. 이를 생성하고 고유성을 보장하려면 [온라인 서비스](https://www.uuidgenerator.net/)를 사용하는 것이 좋습니다.|
| version|Vector [a, b, c] or [SemVer](https://semver.org/) String| [majorVersion, MinorVersion, revision] 형식의 팩 버전입니다. 버전 번호는 이전에 추가한 적이 있는 팩을 추가할 때 사용됩니다. 버전이 더 높으면 새 팩이 이전 팩을 대체하고, 같거나 낮으면 무시됩니다.|

### modules

| Name| Type| Description |
|:-----------|:-----------|:-----------|
|description| String| This is a short description of the module. This is not user-facing at the moment but is a good place to remind yourself why the module is defined. |
|type| String|  This is the type of the module. Can be any of the following: `resources`, `data`, `world_template` or `script`. |
|uuid| String| This is a unique identifier for the module in the same format as the pack's UUID in the header. This should be different from the pack's UUID, and different for every module. |
| version| Vector [a, b, c] or [SemVer](https://semver.org/) String | This is the version of the module in the same format as the pack's version in the header. This can be used to further identify changes in your pack. |
|lanugage| String| Only present if `type` is `script`.  This indicates the language in which scripts are written in the pack.  The only supported value is `javascript`. |

> [!IMPORTANT]
> In order to submit any content to the marketplace, the version `a` value will need to be set to a value greater than 0. e.g `"version": [1, 0, 0]` or `"version": "1.0.0"`

### dependencies

| Name| Type| Description |
|:-----------|:-----------|:-----------|
|uuid| String| This is the unique identifier of the pack that this pack depends on. It needs to be the exact same UUID that the pack has defined in the header section of its manifest file. |
|version| Vector [a, b, c] or [SemVer](https://semver.org/) String |  This is the specific version of the pack that your pack depends on. Should match the version the other pack has in its manifest file. |

### capabilities

| Name| Description |
|:-----------|:-----------|
| chemistry| The pack can add, remove, or modify chemistry behavior. |
| editorExtension| Indicates that this pack contains extensions for editing. |
| experimental_custom_ui| The pack can use HTML files to create custom UI, as well as use or modify the custom UI. |
| raytraced| The pack uses Ray Tracking functionality and may use custom shaders. |

### metadata

|Name| Type| Description |
|:-----------|:-----------|:-----------|
| authors| Array| Name of the author(s) of the pack |
| license| String| The license of the pack |
| generated_with | JSON Object | This is the tools used to generate a manifest.json file. The tool names are strings that must be [a-zA-Z0-9_-] and 32 characters maximum. The tool version number are semver strings for each version that modified the manifest.json file. |
| url| String| The home website of your pack |

## Examples

Listed below are two examples showcasing how a manifest.json file can be written for a behavior pack and a resource pack.

### Behavior Pack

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

### Resource Pack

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