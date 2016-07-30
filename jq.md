* [jq](https://stedolan.github.io/jq/) -- 轻量级 JSON 处理工具

示例：

    jq '.[] | {message: .commit.message, name: .commit.committer.name}'
    jq '.[0] | {message: .commit.message, name: .commit.committer.name}'
    jq '[.[] | {message: .commit.message, name: .commit.committer.name}]'
