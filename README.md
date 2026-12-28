# flaky-tests

E2E テスト・並列実行環境で発生した flaky test の事例と対策パターン集。

## 索引

### テスト分離・並列実行

- [全データ更新ジョブによるテスト間干渉](./global-data-modification-interference.md) — 全行 `InsertOrUpdate` するジョブテストが、他テストのセットアップデータを上書きする
- [グローバル集計値の before/after 比較が並行書き込みで揺れる](./global-aggregate-before-after-assertion.md) — 全件横断 API の件数 before/after 比較が、無関係な並行テストの commit で ±1 ずれる。観測を自テストのエンティティに絞り、ID 集合で比較する
- [テストデータのハードコード値とドメイン定数の不一致](./hardcoded-domain-values-in-test-data.md) — 不正値が DB に残り、別テストの全件取得 API で変換エラーになる
- [意味を持つ固定値が主キーのグローバルテーブルは、キー空間をテストごとに分割しないと衝突する](./fixed-key-collision-in-shared-keyspace.md) — 主キーが時刻・境界値などの意味を持つ値だと UUID 化できず、コピペで同じ値が複数テストに現れ、seed 衝突や他テストの行の横取り削除が起きる。テスト名をキーにした割り当て表でキー空間を分割する
- [乱数でずらした時刻は、片側だけの範囲条件で読むテストを隔離しない](./random-offset-does-not-isolate-one-sided-range-query.md) — 「指定時刻以前すべて」のような片側条件では、相手の行が自分より古いだけで混ざる。衝突でなく順序の問題なので、乱数の範囲を広げても直らない
- [プロセス共有キャッシュによる test-scoped fake override の無効化](./process-shared-cache-vs-tid-scoped-fake.md) — サービス側のキャッシュが tid スコープ fake を貫通してしまう
- [プロセス共有 singleflight がリーダーの ctx キャンセルを無関係なフォロワーへ伝搬させる](./singleflight-shared-ctx-cancellation-propagation.md) — `Do` 内で呼び出し元の ctx を使うと、リーダーのキャンセルが同じキーを待つ無関係なリクエストを巻き込む
- [キャッシュ／singleflight のキーが「結果が依存する入力」を取りこぼす](./coalescing-cache-key-omits-result-dependency.md) — キーに `now` を含めず、時刻をずらしたテストが実時刻のリーダーの結果を受け取る。`now` を TTL 幅に丸めてキーへ含める
- [逐次ループの並行化におけるループキャリー依存性の見落とし](./loop-carried-dependency-in-concurrent-test-setup.md) — 並行ループ化で暗黙の実行順序依存が壊れる
- [セットアップ・クリーンアップの順序が引き起こす孤立参照](./setup-cleanup-order-orphan-reference.md) — LIFO cleanup で親子の片方だけが残る中間状態を、並行のグローバル走査が踏む
- [並行取得の「先着エラー」非決定性とエラー→ステータスマッピングの取りこぼし](./errgroup-first-error-status-mapping-gap.md) — errgroup が返す先着エラーが非決定的で、マッピング層が一部センチネルを取りこぼすと観測ステータスが揺れる
- [共有フィクスチャプールの再利用による残留状態の干渉](./shared-fixture-pool-residual-state.md) — 再利用される共有プールが副作用を蓄積したエンティティを配り、「初期状態」前提のテストが揺れる
- [共有キューに残った仕事が、1 回 1 件のワーカーを叩くテストの検証対象をずらす](./queue-residue-shifts-single-shot-worker-target.md) — 「最古 1 件だけ処理する」ワーカーのテストが、他テストの残骸を処理してしまう。ロックでは防げず、空振りしてもアサーションが通る
- [テストヘルパーの「直接DB→API/usecase経由」化が生む隠れた共有依存とロック抜け](./helper-api-routing-hidden-shared-dependency.md) — ヘルパーを本物のリクエスト処理経由に変えると、共有マスタへの依存とロック義務が暗黙に増える
- [状態共有する逐次サブテストの途中失敗によるカスケード失敗](./stateful-sequential-subtests-cascade-on-midstep-failure.md) — 途中 1 ステップの失敗が後続の連鎖失敗を量産する。失敗時は `break` で打ち切る
- [「起動時に 1 回書く → 以降 read-only」の共有状態に遅延初期化を後付けすると、読み取りが無防備なまま並行書き込みが可能になる](./lazy-init-retrofit-breaks-write-once-model.md) — 遅延初期化アクセサの追加で「書き込みは起動時だけ」の前提が崩れ、テストが 2 番目の書き手となってデータ競合が起きる。`sync.OnceValues` で解消する

### 時刻・境界

- [時刻境界で失敗するフレーキーテストの原因と対策](./flaky-test-time-boundary-patterns.md) — クライアント／サーバーの時刻計算ずれ
- [現在時刻から導出される値のハードコードによる Flaky Test](./hardcoded-season-from-current-time.md) — 季節・期間区分などをハードコードしている
- [月末境界による Flaky Test：月別設定値の切り替わり](./month_boundary_master_data_switch.md) — 月をまたぐとマスターデータが切り替わる
- [月単位の日付演算が正規化で繰り上がり、「前月」が「当月」になる](./month-arithmetic-normalization-overflow.md) — `AddDate(0, -1, 0)` が `6/31` → `7/1` と正規化し、年 7 日だけ 100% 失敗する。日を 1 に丸めてから月を加減算する
- [コードに埋め込んだ公開日時が、現在時刻で走る既存テストを時限爆弾にする](./fixed-release-cutover-time-bombs-wallclock-tests.md) — 境界日時を定数で固定すると、`time.Now()` で走る既存テストが公開日から突然落ちる。境界を入れる PR で影響テストを洗い出す
- [業務時間境界をまたぐテストデータによるフレーキーテスト](./time-frame-boundary-crossing.md) — 相対時刻がドメイン固有の日付境界をまたぐ
- [テストデータの有効期限が次の暦境界とちょうど一致するパターン](./data-lifetime-aligned-to-day-boundary.md) — 暦境界アンカーの StartTime と整数倍 duration の組み合わせで、テスト実行中の境界跨ぎでデータが消失する
- [壁時計の後方ステップ（NTP補正）による順序依存テストのフレーキー失敗](./wallclock-backward-step-by-ntp.md) — NTP補正で `time.Now()` が後方ジャンプし、作成時刻DESCソートが作成順前提と食い違う。macOS `timed` ログでの追跡方法付き
- [deadline 到達時のステータスコードは client timer と server 応答のレースで揺れる](./deadline-arrival-status-race-client-vs-server.md) — 期限の瞬間に両端のタイマーが競い、`DeadlineExceeded` と `Unavailable` が揺れる。単一コードへの固定アサートをやめる
- [「遅い応答」を演じる fake が、伝播された deadline で抜けて成功を返すと結果が揺れる](./fake-replies-success-at-propagated-deadline.md) — fake が `ctx.Done()` 後に成功を返し、成功か失敗かそのものが揺れる。抜けたら ctx のエラーを返す
- [テストが注入した「今」が運ぶ途中で秒に切り捨てられ、直前に作ったデータが「今以前」から外れる](./injected-now-truncated-by-transport-precision.md) — 注入時刻を秒精度で送ると、同じ秒に作ったデータが「今以前」から漏れる。次の秒に切り上げるか、精度を保って送る

### ロック・並行制御

- [E2E テストの並列実行を高速化する MultiLock の設計と実装](./e2e_test_lock_optimization_multilock.md) — Hold and Wait 解消のためのロック設計
- [ロック競合による性能劣化](./lock_contention_performance_degradation.md) — 一部ロック保持中に他ロック待機でカスケードブロック
- [排他制御の削除・縮小リファクタの非対称リスク](./lock-reduction-asymmetry.md) — 「不要に見える」保護削除の見落とし
- [ユニークキー INSERT でも「最新を選ぶグローバルセレクタ」を奪うと writer になる](./unique-insert-hijacks-global-latest-selector.md) — 自分専用の行しか触らなくても、`ORDER BY version DESC LIMIT 1` 等の選択結果を差し替えるなら Exclusive が必要
- [本番の読み取り範囲が変わると、既存テストの「ロック不要」の理由が黙って崩れる](./read-scope-change-invalidates-lock-exemption.md) — 本番 PR が読み取り条件を変えると、ロックを取らないテストが干渉する側になる。「取らない理由」を読み取り条件で書く
- [時刻から作った世代 ID が重複し、排他ロックで順番に動いたジョブの結果が 1 つに混ざる](./second-granularity-generation-id-merges-serial-jobs.md) — 秒精度の世代 ID が同じ秒の 2 回の実行で重複する。共通ヘルパーで前回の秒が過ぎるまで待つ

### クエリ・データ意味論

- [DB クエリの LIMIT と後フィルタリングによるフレーキーテスト](./db_query_limit_with_post_filtering.md) — 小さい LIMIT がフィルタ後 0 件を引き起こす
- [keyset ページネーションの tie-breaker 欠如による行の取りこぼし](./keyset-pagination-missing-tiebreaker.md) — 非一意なソートキーに strict `<` だけで cursor を組むと、同値行がページ境界で脱落する
- [複数スナップショットで組み立てる読み取りが「どの時点にも存在しなかった状態」を観測する](./multi-snapshot-read-composes-nonexistent-state.md) — 複数回に分けた読み取りの合間に削除が入り、存在し得ない組み合わせを観測する。書き込み側の原子性では防げず、読み取りを 1 スナップショットに束ねる

### DB 実装依存（エミュレータ vs 本番エンジン）

- [テスト用DBエミュレータと本番DBエンジンの挙動差で表面化する flaky](./emulator-vs-production-db-divergence.md) — エミュレータの緩い行順序・分離レベルが非決定性を隠し、本番相当 DB でのみ落ちる
- [エミュレータの直列化に隠されていた並列サブテストのデータ競合](./data-race-masked-by-emulator-serialization.md) — 並列サブテストの共有変数への書き込み競合が、エミュレータの直列化で `-race` にも検出されず、本番相当エンジンで顕在化
- [トランザクション内の retryable エラー（Aborted）握りつぶしがクライアント自動リトライを無効化する](./swallowed-in-tx-retryable-error-defeats-client-retry.md) — tx 内で `Aborted` を握りつぶすと自動リトライが効かない。エミュレータは受理し、本番相当エンジンは拒否する
- [トランザクション再試行で使い回すモデルへの ID 書き戻しが INSERT を UPDATE に転落させる](./tx-retry-model-mutation-flips-insert-to-update.md) — 再試行をまたいで ID 書き戻しが残り、2 回目が UPDATE になって `row not found`。試行冒頭で状態を復元する
- [呼び出しを記録するテストダブルが、打ち切られたトランザクション試行の分まで数える](./recording-fake-counts-aborted-tx-attempts.md) — Aborted 再試行の分も記録され「1 件」のアサーションが落ちる。件数でなく中身の同一性で確かめる

### テスト基盤・コンテナ実行環境

- [エミュレータへの書き込みが単一コネクションの転送スタックで稀にタイムアウトする](./single-connection-stall-hangs-fixed-deadline-write.md) — コンテナのポートフォワード中継が 1 本のフローだけを宙吊りにする。短タイムアウト × 新コネクションでリトライする
- [ホスト名で張った gRPC 接続の初回 DNS 解決が per-call 締切を食い潰す](./hostname-dial-defers-dns-into-per-call-deadline.md) — `localhost` の DNS 解決が初回 RPC の締切内で詰まり `DeadlineExceeded` になる。IP リテラルで dial する
- [テストランナーの結果キャッシュがヒットして「テストの副作用」が実行されない](./test-cache-hit-skips-server-startup-side-effect.md) — `go test` で起動するサーバが、キャッシュヒット時に起動されない。`-count=1` と ready 通知の検証で防ぐ

### テスト戦略全般

- [長時間ランニングテストの重要性](./importance-of-long-running-tests.md) — テストは「バグの不在」を証明できない
- [テストが被験対象と同じ表から期待値を引くと、その対応の検証が同語反復になる](./test-derives-expectation-from-subject-under-test.md) — 期待値を実装と同じマスターから引くと、表の誤りが両辺で一致して検出されない。期待値はテスト側の fixture に持つ

### 開発プロセス・PR 分割

- [単独で検証できない単位への PR 分割が、統合時にしか現れない不整合を「フレーク」として噴き出させる](./contract-change-split-across-unverifiable-prs.md) — 値の意味を変える変更を契約・実装・テストに分割すると、各 PR は緑でも統合状態が落ちる。単独で検証可能な単位で分割する
- [文字列キーで疎結合された設定の改名が、参照側に届かず既定値へ静かに落ちる](./renamed-string-key-falls-back-to-default-instead-of-erroring.md) — 改名されたキーが参照側に届かず、エラーにならず既定値へフォールバックする。キー定数を共有し、未知キーをエラーにする
