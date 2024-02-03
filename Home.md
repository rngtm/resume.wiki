

## 参考リンク
- [職務経歴書をGitHubで管理しよう](https://qiita.com/okohs/items/abcad0b4aefa585bc50b) <br>
- [GitBookでWebサイトを作ってGitHub Pagesで公開する方法](https://r-ngtm.hatenablog.com/entry/2020/06/18/193235) <br>

## Resumeの更新手順

参考
https://www.npmjs.com/package/gitbook

Git Bashを開き、コマンドをたたいていく

環境構築
```shell
npm install -g gitbook-cli
```

gitbookの確認
```shell
gitbook serve
```

### 目次の作成
TOC Generatorを利用

resume.mdが更新されると、自動で目次を作るGitHub Action
> .github\workflows\toc.yml

```yml
on: push
name: TOC Generator
jobs:
  generateTOC:
    name: TOC Generator
    runs-on: ubuntu-latest
    steps:
      - uses: technote-space/toc-generator@v4
        with: 
          TOC_TITLE: Details
          TARGET_PATHS: resume.md 
          FOLDING: true
```