
## PyPIへのリリース
### 本番
```
$ poetry build
$ poetry publish
```

[ja\-timex · PyPI](https://pypi.org/project/ja-timex/)

### テスト

```
$ poetry build
$ testpypipoetry publish -r testpypi
```

[ja\-timex · TestPyPI](https://test.pypi.org/project/ja-timex/)


## ドキュメントの更新

`docs/*`ブランチを作成すると、GitHub Actionsによりドキュメントがビルドされ、[ja-timex/docs](https://github.com/ja-timex/docs)にコミットされる。

```
$ git checkout -b docs/20210801
$ git push 
```

[ja\_timex documentation](https://ja-timex.github.io/docs/)