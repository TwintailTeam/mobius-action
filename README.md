# mobius-action

<!-- TOC -->
* [mobius-action](#mobius-action)
    * [Usage](#usage)
    * [Inputs](#inputs)
    * [Contributing](#contributing)
<!-- TOC -->

## Usage

Runs the [mobius](https://github.com/TwintailTeam/mobius) release matching the action tag.

Workflow:

```yaml
- uses: actions/checkout@v7
- uses: TwintailTeam/mobius-action@v1.0.1
  with:
    configs: configs
    repository: games
```

Default branch:

```
.github/workflows/update.yml
```

Manifest branches:

```
configs/
  mobius.yml
  providers/
  schemas/
  static_configs/
repository.json
<id>.ttm
```

You can find example files in `examples/default-games.yml` and `examples/default-runners.yml`.

## Inputs

- `command`: `encode`, `decode`, `extract` or `games`, default `encode`
- `biz`: space separated biz ids, default all
- `configs`: config directory, default `configs`
- `repository`: `games` or `runners`, required for `encode` and `decode`
- `out`: manifest directory, default `.`
- `provider`: provider or provider/region, default all
- `level`: zstd level
- `fresh`: default `false`
- `compact`: default `false`
- `save-responses`: directory
- `offline`: directory
- `json-out`: directory
- `message`: proto message
- `fail-on-error`: default `false`
- `mobius-repository`: default `TwintailTeam/mobius`

Output: `failed`.

## Contributing

Feel free to open issues and pull requests for fixes and related issues, they will be addressed in order of priority that maintainers choose!
