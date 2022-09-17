

## 参考リンク
[職務経歴書をGitHubで管理しよう](https://qiita.com/okohs/items/abcad0b4aefa585bc50b)


### 目次の作成
TOC Generatorを利用

.github\workflows\toc.yml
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