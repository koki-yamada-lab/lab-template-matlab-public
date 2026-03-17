# MATLAB Project機能の運用ルール

## 目的

この文書は、研究室メンバーが MATLAB Project を使うときに、

- Project にファイルを追加すると何が起こるか
- どのファイル・ディレクトリを追加すべきか
- 逆に追加しないほうがよいものは何か
- Project、Project Path、Git の違いは何か

を統一的に判断できるようにすることを目的とする。

本ガイドの基本方針は次の一文に要約できる。

> **Project に追加するのは「共同で管理し、再現し、保守したいもの」。**
> **Project Path に追加するのは「実行時に MATLAB から見つけさせたいもの」。**
> **Git で追跡するのは「版管理したいもの」。**

この 3 つは似ているようで別の機能であるため、分けて考える。

---

## 1. Project にファイルを追加すると何が起こるか

Project にファイルを追加すると、そのファイルは **MATLAB Project の正式な管理対象** になる。  
単にプロジェクトルート配下に置かれているだけのファイルとは違い、Project の機能から明示的に扱えるようになる。

主な効果は次のとおり。

### 1.1 Project パネルから一元管理できる

Project に追加したファイルは、Project パネル上で管理しやすくなる。たとえば、

- Project への追加・削除
- Project 内での移動や整理
- フィルタ表示
- ラベル付け
- ショートカット作成
- startup / shutdown 対象への指定

などの操作を Project の文脈で実施できる。

### 1.2 ラベルを付けられる

Project ではファイルにラベルを付けて分類できる。  
たとえば `Classification` カテゴリでは、`Design`、`Artifact`、`Derived`、`Test` などの分類が使われる。

この仕組みにより、

- テストだけを見たい
- ドキュメントだけを見たい
- 生成物を除外したい

といった整理がしやすくなる。

### 1.3 ショートカットを作れる

よく使う実行ファイルや作業入口を Project のショートカットとして登録できる。  
例:

- 実験実行スクリプト
- テスト起動スクリプト
- 図生成スクリプト
- 初期設定スクリプト

### 1.4 startup / shutdown に組み込める

Project を開いたとき・閉じたときに自動実行したい処理を登録できる。  
たとえば、

- 起動時に必要なパス設定を行う
- 共通設定を読み込む
- 終了時に後始末を行う

といった運用に使える。

### 1.5 依存関係解析・影響解析の対象になる

MATLAB Project は依存関係グラフを扱える。  
そのため、追加したファイル群について、

- あるスクリプトの実行に必要なファイル
- あるファイルを変更したときに影響を受けるファイル

を調べやすくなる。

### 1.6 Project checks の対象になる

Project checks を使うことで、たとえば次のような問題を検出しやすくなる。

- 欠落ファイル
- 未保存ファイル
- source control 下にあるのに project に入っていないファイル
- 派生ファイルの混入
- startup / shutdown の問題

共同開発や引き継ぎ時には特に有用である。

---

## 2. Project に追加しても自動では起こらないこと

Project に追加すると便利だが、次の機能は **別機能** であり、自動で同時に起こるわけではない。

### 2.1 MATLAB の search path に自動で入るわけではない

Project に追加しただけでは、関数やクラスが MATLAB から自動で見つかるとは限らない。  
実行時に見つけさせたいフォルダは、**Project Path** として別途追加する必要がある。

したがって、

- **Project 追加** = 管理対象化
- **Project Path 追加** = 実行時に見つけられるようにする

という違いがある。

### 2.2 Git に自動で add / commit されるわけではない

Project 管理と Git 管理は別である。  
Project に追加したからといって、自動で Git に `add` や `commit` されるわけではない。

したがって、

- **Project** = MATLAB 上の管理単位
- **Git** = 版管理の単位

と考える。

### 2.3 `.git` を Project に入れる必要はない

`.git` は Git の内部メタデータ用ディレクトリである。  
研究室メンバーが日常的に扱う研究コード・設定・文書とは役割が違うため、Project に追加しない。

---

## 3. 追加すべきかどうかの判断基準

次のどれかに当てはまるなら、Project 追加を推奨する。

1. **研究・開発の主要成果物である**  
   例: 実装コード、テスト、設定ファイル、再現用スクリプト、主要ドキュメント

2. **他メンバーが見つけやすいべきファイルである**  
   例: 実験の入口、README、運用文書、図生成スクリプト

3. **依存関係や影響範囲を追いたい**  
   例: `src/` 配下の関数群、主要な `scripts/`、`tests/`

4. **ラベルやショートカットの対象にしたい**  
   例: 頻用スクリプト、テスト群、配布対象文書

5. **長期的に保守する**  
   一時的ではなく、今後も参照・更新されるファイル

逆に、次の性質が強い場合は通常は追加しない。

- 一時的である
- 再生成可能である
- 大量に増える
- ローカル環境に依存する
- 個人専用メモである
- Git や外部ツールの内部管理用である

---

## 4. ディレクトリごとの推奨方針

### `src/`

**Project に追加する。**  
研究実装の本体であり、依存関係解析や保守の対象になるため。  
通常は **Project Path にも追加する**。

### `tests/`

**Project に追加する。**  
テストは明確に管理対象にすべきである。  
通常は **Project Path には常時載せなくてよい**。

### `scripts/`

**Project に追加する。**  
実験実行や図生成の入口として重要である。  
ただし、通常は **Project Path に入れない**。  
理由は、スクリプト名の衝突や、意図しない呼び出しを避けるためである。

### `config/`

**Project に追加する。**  
設定ファイルは再現性の中心なので、Project の正式管理対象にする。  
通常は **Project Path 追加不要**。

### `docs/`

**Project に追加してよい。**  
README、運用文書、実験手順書、研究ノートの整理先として有用である。  
通常は **Project Path 追加不要**。

### `data/`

**原則として Project 追加は最小限。**  
小さなサンプルデータや再現確認用の軽量データは含めてもよい。  
ただし、大規模データや頻繁に入れ替わるデータは避ける。

### `outputs/`, `results/`, `logs/`, `cache/`

**通常は追加しない。**  
これらは生成物・一時物になりやすく、Project 管理対象として固定するメリットが小さい。

### `.git`

**追加しない。**  
Git の内部管理用ディレクトリであり、Project の管理対象ではない。

---

## 5. 研究室としての推奨ルール

### 5.1 基本ルール

- `src/`, `tests/`, `scripts/`, `config/`, `docs/` は原則 Project に追加する。
- Project Path には原則 `src/` のみ追加する。
- `tests/` や `scripts/` は通常 Project Path に載せない。
- `outputs/`, `logs/`, `cache/` は通常 Project に追加しない。
- `.git` は Project に追加しない。

### 5.2 startup / shutdown の使い方

startup では、**再現に必要な最小限の環境初期化**だけを行う。  
例:

- 必要な path 設定
- 外部依存の確認
- 共通設定の読み込み

shutdown では、必要がある場合に限って後処理を行う。  
複雑すぎる自動処理は避ける。

### 5.3 ラベル運用

最低限、次の考え方で十分である。

- テスト関連 → `Test`
- ドキュメント類 → `Artifact`
- 生成物 → `Derived`
- 実装本体 → `Design`

必要に応じて custom label を追加してもよいが、増やしすぎない。  
ラベルは「役割が安定しているもの」に使う。

---

## 6. 簡易チェックリスト

次の質問に **2 つ以上 Yes** なら、Project 追加を推奨する。

- 研究の本体コード・設定・テスト・主要文書であるか
- 他メンバーが見つけやすい必要があるか
- 依存関係や影響範囲を追いたいか
- ラベルやショートカットを付けたいか
- 長期的に保守するか

逆に、次の性質が主なら通常は追加しない。

- 一時的
- 再生成可能
- 巨大
- 個人ローカル専用
- Git やツールの内部管理用

---

## 7. 推奨する最小構成

```text
project-root/
├── src/          # Project追加, Path追加
├── tests/        # Project追加
├── scripts/      # Project追加
├── config/       # Project追加
├── docs/         # Project追加
├── data/         # 必要最小限のみ
├── outputs/      # 通常は追加しない
├── logs/         # 通常は追加しない
├── cache/        # 通常は追加しない
├── .git/         # 追加しない
└── myproject.prj
```

---

## 8. まとめ

- **Project に追加する**: 共同で管理し、再現し、保守したいもの
- **Project Path に追加する**: 実行時に MATLAB に見つけさせたいもの
- **Git で追跡する**: 版管理したいもの

この 3 つを分けて考えると、Project の運用がかなり整理しやすくなる。

研究室としては、まず

- `src/`
- `tests/`
- `scripts/`
- `config/`
- `docs/`

を Project に追加し、Project Path は `src/` を中心に最小限にする運用を基本とするのがよい。

---

## 参考資料

以下は、本ガイドを作成する際に参照した MathWorks の公式ドキュメント。

- [MATLAB Projects](https://www.mathworks.com/help/matlab/projects.html)
- [matlab.project.Project — Project object](https://www.mathworks.com/help/matlab/ref/matlab.project.project.html)
- [Manage Project Files](https://www.mathworks.com/help/matlab/matlab_prog/manage-project-files.html)
- [Manage Project Settings, Path, Labels, and Startup and Shutdown Tasks](https://www.mathworks.com/help/matlab/matlab_prog/manage-project-settings-path-labels-and-startup-and-shutdown-tasks.html)
- [Run Project Checks](https://www.mathworks.com/help/matlab/matlab_prog/run-project-checks.html)
- [Use Source Control with MATLAB Projects](https://www.mathworks.com/help/matlab/matlab_prog/use-source-control-with-projects.html)
- [matlab.git.GitRepository — Git repository object](https://www.mathworks.com/help/matlab/ref/matlab.git.gitrepository.html)
- [gitinit](https://www.mathworks.com/help/matlab/ref/gitinit.html)

