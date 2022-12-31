## Function Policy
- 攻撃に特化したスコアアプリを作る
- 6人制3, 5セットに対応する
- iPad + 横向きのみ対応する
- 日本語のみ対応する

## Phase1 Fuctions
- アプリ起動時にスプラッシュが表示される
- 自チームのメンバー情報が登録できる
- 何セットマッチの試合か設定できる
- 自チームの攻撃パターンが登録できる(e.g. A B 時間差)
- スパイクがどうなったか(決まった、崩した、ミスった)
- 相手チームの情報を複数登録できる
- オンボーディング
- 試合結果一覧が閲覧できる
- 試合結果の履歴が削除できる
### Tech Task
- ライセンス表示
- Firebase
  - Analytics
  - Crashlytics
  - Performance
- スプラッシュ用のロゴつくる
- アプリアイコンつくる
- ストアスクショつくる
- (Twitter公式アカウントつくる)
### Design
https://www.figma.com/file/CQDOiNhHb85rnaPqOMJCeh/AttackVScore?t=NBxW7EHlUmPFeCf4-1

#### v1.0_システム構成図

<img width="800" alt="v1 0_システム構成図" src="https://user-images.githubusercontent.com/14815771/210129210-997c90a0-2849-43e5-87e5-66b911c55678.png">

#### v1.0_画面遷移図

<img width="2100" alt="v1 0_画面遷移図" src="https://user-images.githubusercontent.com/14815771/210129214-294260f6-77f3-4138-9551-8540c77af91b.png">


## Phase2 Fuctions
- PDF表示・書き出し(試合レポート)
- ペンシルでスパイクコースを描いてアタックコースの統計データが見れる
- スパイクがどうなったか(どこに打ったか)
- 得点の推移(テレビでよく見るやつ)
