# 研究室のMATLAB用のテンプレート

このテンプレートでは，MATLABのproject機能を使うことを前提にしています．  
project機能については以下を参照:  
[プロジェクトの作成](https://jp.mathworks.com/help/matlab/matlab_prog/create-projects.html#d126e68402)

## 使い方

1. 新しくリポジトリを作るタイミングで，GitHub の **`Start with a template`** からこのテンプレートを選んでリポジトリを作成する。
2. 作成したリポジトリを clone する。
3. MATLABを起動し，MATLABのファイルビューからcloneしてきたリポジトリの`lab-template-matlab.prj`をダブルクリックして，プロジェクトを開く
4. MATLABの画面上の`アプリ`タブの右にプロジェクトというタブが出てくるので，その中の「設定」をクリック
5. 「プロジェクト設定」が開くので「詳細」の「名前」を自身の研究プロジェクト名に変更する．ただし，英語でハイフン区切りで名前をつけてください (自分で作ったリポジトリ名と同じで良いです)．
6. MATLABを起動し，MATLABのファイルビューから`lab-template-matlab.prj`のファイル名を，上で設定したプロジェクト名に変更する．

### プロジェクトにpathを通す

プロジェクト機能を使っている場合は以下の方法でpathを通すのが良いです．  
「プロジェクト」タブ → 「設定」 → 「詳細」 → 「検索パス」でパスを使いしたいディレクトリを追加すれば，プロジェクト起動時にpathが自動で通ります．  
あらかじめ，いくつかのディレクトリに対しては検索パスに追加しています．


### プロジェクト機能の運用ルール

MATLABのプロジェクト機能の運用についての推奨ルールは以下の資料にまとめています．  
[docs/matlab-project-rules.md](docs/matlab-project-rules.md)

### プロジェクト機能の便利な使い方

以下のようにして，プロジェクトルートを簡単に取得できる．

```matlab
proj = currentProject();
rootDir = proj.RootFolder;
```

プロジェクトルートを起点にしてパスを書くことで，どこから実行してもエラーを出さないようにできる．また，他の人の環境でも問題なく動くようにできる．

例: 
```
imgFilePath = fullfile(rootDir, 'data', 'test_img.png');
```

## MATLABのコーディングガイドラインについて

MATLABを書く人は以下のMATLAB-Coding-Guidelinesを読んでおきましょう．

公式 (英語): https://github.com/mathworks/MATLAB-Coding-Guidelines  
日本語版: https://github.com/minoue-xx/MATLAB-Coding-Guidelines  

### `codeAnalyzerConfiguration.json`によるコードアナライザーのカスタムチェック

上記のコーディングガイドラインで提供されている，`codeAnalyzerConfiguration.json`によるコードアナライザーのカスタムチェックの設定をしています．これにより，コーディングガイドラインに逸脱した記法については，MATLABエディタでは下線が出て警告をしてくれます．

[カスタム チェックの有効化および既存のチェックの構成](https://jp.mathworks.com/help/matlab/matlab_prog/check-code-for-errors-and-warnings.html#mw_cd3b229e-1852-44bb-9acc-54329c79471c)

## MATLABプロジェクトのディレクトリ構造

MATLABのプロジェクトでは以下のディレクトリ構造を使います．`lab-template-matlab`のテンプレートリポジトリではこのディレクトリ構造を採用しています．

```
project/
├── README.md                 # プロジェクト概要
├── configs/                  # configファイルを保存
├── data/                     # データセットを保存
├── docs/                     # ドキュメントや実験ノートを保存
├── models/                   # 保存した学習済みモデルを保存
├── outputs/                  # 実験結果を保存
├── resources/                # MATLABのプロジェクト定義ファイルが保存される
├── scripts/                  # 実行スクリプトを保存
├── src/                      # 自作の関数やクラスを保存
└── tests/                    # テストコードを保存
```

## configについて

MATLABでは，pythonのようにconfigファイルから設定を読み込んで実験を行うという機能がそこまで充実していません．基本的には，設定ファイルを`json`で書いて，MATLABの`jsoncode`で読み込むという運用になるかと思います．もしくは，configを構造体で記述し，それを返す関数をconfigとして扱うという運用でも良いかもしれません．

MATLABでhydra.utils.instantiateを使ったconfig管理をある程度再現する方法については，リポジトリ[example-config-matlab](https://github.com/koki-yamada-lab/example-config-matlab)を参考にしてください．

## テストコードについて

このディレクトリにはテストコードを置きます．MATLABのテストコードの書き方は以下を参考にしましょう．`pytest`でできることは大抵MATLABでもできると思います．色々と書き方はありますが，クラスベースのユニットテストがおすすめです．`pytest`の使い方がわかっていれば，なんとなくでも使えると思います．

### MATLAB公式のテストコードに関するドキュメント

とりあえず，[ユニットテストの記述](https://jp.mathworks.com/help/matlab/write-unit-tests.html?s_tid=CRUX_lftnav)のドキュメントを読めば使い方はわかると思います．特に役に立つドキュメントを以下にまとめて置きます．

- [クラスベースのユニットテスト](https://jp.mathworks.com/help/matlab/matlab_prog/class-based-unit-tests.html)
- [検証、アサーション、その他の検定の表](https://jp.mathworks.com/help/matlab/matlab_prog/types-of-qualifications.html)
- [クラスを使用するセットアップ コードと破棄コードの記述](https://jp.mathworks.com/help/matlab/matlab_prog/write-setup-and-teardown-code-using-classes.html)
- [クラスベースのテストでのパラメーターの使用](https://jp.mathworks.com/help/matlab/matlab_prog/use-parameters-in-class-based-tests.html)

---