# ClaudeRuntime_externalrunner API Reference

パッケージ: `ClaudeRuntime`
文脈: `ClaudeRuntime``
GitHub: https://github.com/transreal/ClaudeRuntime_externalrunner

外部 WolframScript runner / launcher (Phase 4.A)。[ClaudeOrchestrator_workflow](https://github.com/transreal/ClaudeOrchestrator_workflow) の External executor フック (`$ClaudeExternalJobLauncher` / `StatusReader` / `Killer`) に実体を与えるプランビング核。

2つの立場で使用する:
- (A) Orchestrator (親) 側: `ClaudeWireExternalRunner[]` でフックへ結線
- (B) runner (子プロセス) 側: `ClaudeRunTaskFromManifest[jobDir]` がエントリポイント

ロード方法: `Block[{$CharacterEncoding = "UTF-8"}, Get["ClaudeRuntime_externalrunner.wl"]]`

## Launcher / Killer

### ClaudeExternalWolframScriptLauncher[jobSpec] → Association
job dir を作り manifest/input/run.wls を書き、wolframscript runner を `StartProcess` で起動する。`$ClaudeExternalJobLauncher` へ結線して使う。
`jobSpec` キー: `"Handler"`, `"Input"`/`"Binding"`, `"JobID"` (省略時は自動生成 `job-<unix>-<hex>`), `"WorkflowID"`, `"AwaitId"`, `"Timeout"` (既定 3600), `"AccessSpec"`, `"ConfidentialHandling"` (`"EncryptedBundle"` または `"ReferenceOnly"`、既定 `"ReferenceOnly"`), `"BootstrapFiles"` (子プロセスが handler 実行前にロードする .wl パスリスト。bare 名はパッケージディレクトリ基準で絶対化、存在しないものは除外), `"Resume"->True` (既存 jobDir で checkpoint resume。既存 input.wxf・manifest を欠落 field の fallback に使い上書きしない), `"SeatPriority"` (0〜100 の整数、既定 40。ユーザー操作起点ジョブは 90 を渡し FE 対話用 Reserve へ食い込める)。
席ゲート: `ClaudeSeatAcquire` (seatbroker) がロード済みなら `"ExternalRunner"` 席を TTL 1800s で取得。取得失敗時は status.json に `ErrorRef "NoSeat"` を書き `<|"Status"->"Failed","Reason"->"NoSeat","SeatPriority"->_,"Retryable"->True|>` を返す。未ロード時は素通り。席は完了 hook / killer / spawn 失敗の各経路で返却される。
起動: `ClaudeSupervisedStartProcess` (processsupervisor) がロード済みならそれ経由 (DoneMarker=output.wxf、DeadlineSeconds=1800)、未ロードなら素の `StartProcess`。環境は `GetEnvironment[]` に `CLAUDE_JOB_ID` を追加して渡す。PID は `ProcessObject` 自身のデータから取得し pid.json (`PID`/`Executable`/`JobID`/`StartedAt`) に書く。spawn 失敗時は status.json に `ErrorRef "LaunchFailed"` を書く。
返り値: `<|"Status"->"Launched", "JobID"->_, "JobDir"->_, "PID"->_|>` (PID 不明時 `None`)。失敗時は `<|"Status"->"Failed","Reason"->"RunnerFileNotResolved"|"JobDirCreateFailed"|"StartProcessFailed"|"ConfidentialEncryptionUnavailable"等|>`。

### ClaudeExternalInProcessLauncher[jobSpec] → Association
job dir/manifest を準備し runner を現在のカーネルで同期実行する (別プロセスを起こさない)。テスト・単一ライセンス環境・短時間タスク用。long-running には使わない (main kernel をブロックする)。

### ClaudeExternalWolframScriptKiller[awaitMeta] → Association
起動済み `ProcessObject` を同一性確認後に終了する。`$ClaudeExternalJobKiller` へ結線して使う。`awaitMeta` キー: `"JobID"`, `"JobDir"`。
返り値: `<|"Killed"->_, "Via"->"ProcessObject"|"PidIdentity"|"SkippedIdentity"|"NoTarget", "JobID"->_, ...|>`。同一セッションなら ProcessObject を kill、cross-restart なら pid.json の PID を probe (alive かつ image が wolframscript) で同一性確認後に kill。不一致は `"SkippedIdentity"` (`"Reason"` 付き: `NoPid`/`NotAlive`/`ImageMismatch`/`NoPidJson`) で誤 kill 回避。いずれの kill 経路でも席を返却する。

### ClaudeWireExternalRunner[] → _
[ClaudeOrchestrator_workflow](https://github.com/transreal/ClaudeOrchestrator_workflow) の External executor フック (`$ClaudeExternalJobLauncher` / `StatusReader` / `Killer`) を本パッケージの実装へ結線する。

## Runner (子プロセス側)

### ClaudeRunTaskFromManifest[jobDir] → _
runner (子プロセス) のエントリポイント。`manifest.wl` を読み、`input.wxf` を読み、Handler を実行し、`output.wxf` と `status.json` (Completed/Failed) を書く。status.json は atomic write (tmp→rename、既存ファイルは先に削除せず上書き rename)。manifest に `"BootstrapFiles"` があれば handler 実行前にロードする。`"AccessSpec"` に `"PolicySnapshot"` があれば NBAccess で検証・適用する (NBAccess 未ロード時は検証スキップ)。機密ジョブ (`EncryptedBundle`) は input/output を暗号化して扱い、error.txt は redact される (`"HandlerFailed (confidential job; details redacted)"`)。manifest 読込失敗時は `status.json` に `ErrorRef "ManifestUnreadable"` を書き `<|"Status"->"Failed","Reason"->"ManifestUnreadable"|>` を返す。

### ClaudeRegisterExternalTaskHandler[name, fn, opts] → String
External task handler を登録する (返り値は name)。`opts` は Association (既定 `<||>`、例 `<|"Backend"->"WolframScript","Checkpointable"->True|>`)。`fn` は `<|"Manifest"->m, "Input"->inputData, "JobDir"->dir, "AccessSpec"->as|>` を受け取り `<|"Status"->"OK"|"Failed", "Result"->_, "Reason"->_|>` の Association を返す関数。handler 本体は DownValue 関数にすること (pure Function 内の `Return[..]` は吸収されず戻り値に漏れ、runner の `!AssociationQ` 判定に拾われる)。handler 内 I/O は `NBChecked*` / `NBCheck*` 経由にする (`ClaudeLintExternalHandler` で検査可)。
例:
```
ClaudeRegisterExternalTaskHandler["MyTask",
  Function[{ctx}, <|"Status"->"OK", "Result" -> ctx["Input"]["data"]|>]]
```

Built-in handlers:
- `"Echo"` — テスト用。入力をそのまま `Result` に返す。
- `"GuardedWrite"` — `NBCheckedFileWrite` 経由でファイルを書く (NBAccess アクセス制御適用)。`Input` に `"Target"->path` を指定可 (省略時 `<JobDir>/guarded.txt`)。scope 外は `"Reason"->"AccessSpecViolation"`、NBAccess 未ロードは `"NBAccessNotLoaded"`、ctx 不正は `"BadContext"`。
- `"ApprovedHeldExpr"` — 承認済みの held expression を `TimeConstrained` で評価する。`Input` (または binding 内 Payload) に `"HeldExpr"->HoldComplete[...]`、`"AllowedHeads"->{...}`、`"TimeConstraint"->n` (既定 `Max[60, Timeout-60]`) を渡す。HeldExpr が無ければ `NoHeldExprInInput`、head 名が `AllowedHeads` に無ければ `HeadNotAllowed:<head>`、head 未定義なら `HeadNotDefined:<head>` (BootstrapFiles のロード漏れ確認)、時間超過は `ExecutionTimedOut:<n>s`、`$Failed`/`$Aborted` は `ExecutionError` で Failed。評価は `Quiet`+`CheckAbort` (途中の無害な message で失敗扱いにしない。結果の形で判定)。結果が `$ClaudeExternalHeldExprResultLimit` (既定 1MB) 超の場合は深さ・長さ・文字数を制限した summary (`Keys`/`Small`/`Short`) に置換。
- `"BulkFileProcessing"`, `"BulkLLMProcessing"`, `"MailFetch"`, `"SourceVaultIngest"` — checkpoint 対応 batch handler (Phase 5)。`Input` に `"Items"->{...}` または `"ItemsRef"->path` (WXF、NBCheckedImport 経由)。items 取得不可は `"NoItemsOrUnreadable"`。`checkpoint/state.wxf` (`Done`/`Results`) に逐次保存し resume 可、`progress.jsonl` に `ItemDone`/`ItemFailed` を追記。item 失敗で停止し `"Reason"->"ItemFailed:<i>:<reason>"`。成功時 `Result -> <|"Count"->n, "Items"->{...}|>`。manifest の `"CredentialRefs"` は `NBResolveCredentialRef` で descriptor 解決し ctx の `"Credentials"` に渡す (secret は持ち回さない)。per-item processor は `$ClaudeBatchProcessorOverrides` で差し替え可。既定: `BulkFileProcessing` は echo (`<|"Id","Processed"|>`)、`BulkLLMProcessing` は `$ClaudeLLMConnector` (item の `"Prompt"`/`"Text"`、未利用可は `LLMConnectorNotAvailable`、失敗は `LLMCallFailed`)、`SourceVaultIngest`/`MailFetch` は各 connector へ委譲 (未利用可なら Failed)。未登録名は `NoProcessor:<name>`。

## Job 管理

### ClaudeExternalJobRoot[] → String
durable な job root (`$ClaudeExternalJobRoot` または `$UserBaseDirectory/ClaudeRuntime/jobs`) を返し、無ければ作成する。

### ClaudeExternalJobRecover[opts] → Association
job root を走査し、status が `Running` だが registry (同一セッションの ProcessObject) に無い孤児 job を回収する。返り値に回収結果 (各 job の `JobID`/`JobDir`/`Killed` 等)。
Options: "Kill" -> True (pid.json 同一性確認後に kill), "Mark" -> True (status を `Expired`、`ErrorRef "OrphanRecovered"` に更新)

## Executor 有効化 / 無効化

### ClaudeActivateExternalExecutor[opts] → Association
External executor を live 稼働させる: launcher/killer 結線 (`ClaudeWireExternalRunner`)、`ClaudeExternalJobPollTick` を共有 polling tick (`ClaudeCode``ClaudeRegisterPollingTick`) へ登録 (Workflow の `ClaudeSubkernelPollTick` があれば `$ClaudeExternalPollTickKey <> "-subkernel"` でも登録)、完了 hook を設定し job 完了時に summary final action を FinalActionQueue へ enqueue。完了時は席を返却する。`opts` は Association (`<||>` 既定)。返り値は結線状況。
Options (Association キー): `"RegisterPoll"->True` (False で polling tick 登録をスキップ)

### ClaudeDeactivateExternalExecutor[] → _
poll tick 登録解除と完了 hook クリアを行う。

## 出力・Final Action

### ClaudeExternalJobSummary[output, completion] → Association
外部ジョブ出力の summary を返す。返り値キー: `JobID`/`Status`/`Head`/`ByteCount`/`OutputRef`/`SourceVaultRef`/`Inlined`/`Preview`。サイズが `$ClaudeExternalInlineLimit` 超なら `Inlined->False` で `Preview` は `Missing["TooLargeToInline"]`。

### ClaudeExternalJobFinalAction[completion, opts] → Association
完了 payload の `OutputRef` を解決し、Notebook へ反映する final action (`WriteNotebookCell`, summary のみ) を構築して返す。本体は inline せず、反映は FinalActionQueue / 承認経由 (single committer)。機密ジョブの output.wxf (封印 record) は復号して summary 化する (復号失敗は `OutputUnreadable`)。
`completion` キー: `"OutputRef"` (必須、相対なら `JobDir` 基準), `"JobDir"`, `"AccessSpec"`, `"JobID"`, `"SourceVaultRef"`, `"TargetNotebook"->NotebookObject` (あれば反映先に設定), `"ResultRetriever"->"関数名"` (指定時は summary コメント付き評価可能 `Input` セル `<retriever>["<jobId>"]` を書く。自動評価はしない)。未指定時は summary テキストの `Text` セル。
Options: "JobDir" -> None, "AccessSpec" -> <||>
返り値: `<|"Status"->"OK", "FinalAction"-><|"Action"->"WriteNotebookCell","Cell"->_,"Source"->"ExternalJob","JobID"->_,"RequiresFinalNode"->True,"Summary"->_,("TargetNotebook"->_)|>|>`。失敗時 `<|"Status"->"Failed","Reason"->"NoOutputRef"|"OutputUnreadable"|>`。

### ClaudeExternalInlineAllowedQ[bytes] → True|False
出力を Notebook へ inline してよいサイズか (`$ClaudeExternalInlineLimit` 以下か) を返す。整数以外 (`Unknown` 等) は安全側 `False`。

## Provider 結線

### ClaudeWireExternalProviders[spec] → Association
provider connector を結線する。引数省略時 (`<||>`) は各 connector の現在の利用可否を返す。実 provider は `claudecode.wl` / `SourceVault.wl` ロード時に `Automatic` 経由で自動利用される。
`spec` キー: `"LLM"`, `"SourceVaultIngest"`, `"MailFetch"`
返り値: `<|"LLM"->Bool, "SourceVaultIngest"->Bool, "MailFetch"->Bool|>`

## Lint

### ClaudeLintExternalHandler[HoldComplete[body]] → Association
handler 本体に raw I/O (`Export`/`Import`/`URLRead`/`StartProcess`/`OpenWrite`/`DeleteFile`/`DialogInput`/`AuthenticationDialog` 等) が直書きされていないか検査する。handler は `NBChecked*` / `NBCheck*` 経由で I/O すべき。
返り値: `<|"Clean"->_, "Violations"->{...}|>`

## ユーティリティ

### ClaudeResolveWolframScriptExecutable[] → String
wolframscript 実行ファイルを解決する。優先順: `$ClaudeWolframScriptExecutable` > `Environment["WOLFRAMSCRIPT"]` > `$InstallationDirectory` 近傍 (`wolframscript.exe`/`wolframscript`) > PATH 上の `"wolframscript"`。

## 設定変数

### $ClaudeWolframScriptExecutable
型: String | Automatic, 初期値: Automatic
wolframscript 実行ファイルの明示パス。非文字列なら `ClaudeResolveWolframScriptExecutable[]` が自動解決する。

### $ClaudeExternalJobRoot
型: String | Automatic, 初期値: Automatic
External job の durable root の明示パス。非文字列なら `$UserBaseDirectory/ClaudeRuntime/jobs` を使う。

### $ClaudeExternalInlineLimit
型: Integer, 初期値: 65536 (64KB)
Notebook へ inline できる出力 `ByteCount` の上限。超過時は ref/summary のみ反映する。

### $ClaudeExternalPollTickKey
型: String, 初期値: `"external-job-poll"`
共有 polling tick への登録キー。

## Mock 注入可能な関数変数

### $ClaudeExternalProcessProbe
型: Function | Automatic, 初期値: Automatic
PID のプロセス情報を返す関数 (`fn[pid] -> <|"Alive"->_, "Executable"->_|> | None`)。`Automatic` は OS 問い合わせ (Windows: `tasklist`)。cross-restart kill の同一性確認 (alive かつ image に wolframscript を含む) に使う。テストで mock 注入可。

### $ClaudeExternalProcessKill
型: Function | Automatic, 初期値: Automatic
PID を強制終了する関数 (`fn[pid] -> Bool`)。`Automatic` は OS kill (Windows: `taskkill /F`)。テストで mock 注入可。

### $ClaudeExternalFinalActionEnqueue
型: Function | Automatic, 初期値: Automatic
完了 final action を enqueue する関数 (`fn[action, accessSpec]`)。`Automatic` は `ClaudeCode``ClaudeEnqueueFinalAction` (ロード時) へ解決。未利用可なら反映されず `"Reason"->"NoEnqueueAvailable"`。テストで mock 注入可。

### $ClaudeLLMConnector
型: Function | Automatic, 初期値: Automatic
`BulkLLMProcessing` が使う LLM 呼出関数 (`fn[prompt]`)。`Automatic` は `ClaudeCode``ClaudeQuerySync` (ロード時) へ解決し、未ロード時は graceful fail (`LLMConnectorNotAvailable`)。鍵は `ClaudeQuerySync` 側が `NBGetAPIKey` で扱う。テストで mock 注入可。

### $ClaudeSourceVaultIngestConnector
型: Function | Automatic, 初期値: Automatic
`SourceVaultIngest` が使う取込関数 (`fn[source]`)。`Automatic` は `SourceVault``SourceVaultIngest` へ解決。テストで mock 注入可。

### $ClaudeMailFetchConnector
型: Function | Automatic, 初期値: Automatic
`MailFetch` が使う取得関数 (`fn[mbox, period]`)。`Automatic` は `SourceVault``SourceVaultMailEnsureLoaded` へ解決。テストで mock 注入可。

## Batch handler override

### $ClaudeBatchProcessorOverrides
型: Association, 初期値: `<||>`
batch handler (`BulkFileProcessing`/`BulkLLMProcessing`/`MailFetch`/`SourceVaultIngest`) の per-item processor を差し替える Association。キー: handler 名、値: `Function[{item, idx, ctx}, <|"Status"->"OK"|"Failed", "Result"->_|>]`。override が最優先で連結される。

## 診断・連携 (内部挙動)

- SIEM emit: spawn 失敗時に `ClaudeCode`Private`iClaudeDiagEmit` (ロード時のみ、Producer "ClaudeRuntime") へ `SpawnFailed` を委譲する。standalone では no-op。
- 席管理: jobId→token registry を保持し、完了 hook / killer / spawn 失敗で `ClaudeSeatRelease`。漏れは TTL 1800s で SeatBroker reaper が回収。
- 機密ジョブ: `NBAccess`$NBCredentialBackend = "SystemCredential"` と SourceVault crypto (NBAccess_crypto + SourceVault_crypto) が必須。未満なら fail-closed (`ConfidentialEncryptionRequiresSystemCredential` / `SourceVaultCryptoNotLoaded`)。

## 実装フェーズ状況

Phase 4.A (実装済み): wolframscript 解決 / durable job root / manifest / pid.json / `StartProcess` 起動 / runner entrypoint + handler registry + テスト用 `"Echo"` handler / status.json atomic write

Phase 4.B (一部実装済み):
- 済: 機密 input/output の実暗号化 (`ConfidentialHandling=="EncryptedBundle"`、SourceVault crypto 委譲)
- 済: error.txt redaction (機密ジョブでは result 本文を吐かない)
- 済: pid.json 同一性確認ベースの cross-restart kill と orphan recovery (`ClaudeExternalJobRecover`)
- 残: `ReferenceOnly` の詳細運用・credential-ref 解決
- 残: NBAccess 本体ロード + PolicySnapshot 適用 + `NBCheck*` I/O guard の完全化
- 残: stdout/stderr.log キャプチャ

## 依存関係

- [ClaudeOrchestrator_workflow](https://github.com/transreal/ClaudeOrchestrator_workflow) — `$ClaudeExternalJobLauncher` / `StatusReader` / `Killer` フックを提供
- [ClaudeRuntime](https://github.com/transreal/ClaudeRuntime) — 親パッケージ
- [ClaudeRuntime_seatbroker](https://github.com/transreal/ClaudeRuntime_seatbroker) — `ClaudeSeatAcquire`/`ClaudeSeatRelease` (任意、未ロード時は素通り)
- [ClaudeRuntime_processsupervisor](https://github.com/transreal/ClaudeRuntime_processsupervisor) — `ClaudeSupervisedStartProcess` (任意、未ロード時は素の `StartProcess`)
- [NBAccess](https://github.com/transreal/NBAccess) — credential store (SystemCredential)、`NBCheck*` I/O guard (cooperative enforcement)
- [NBAccess_crypto](https://github.com/transreal/NBAccess_crypto) — 機密ジョブの暗号化 (`SourceVaultSealPayload`/`UnsealPayload`)
- [claudecode](https://github.com/transreal/claudecode) — `ClaudeQuerySync`、`ClaudeRegisterPollingTick`、`ClaudeEnqueueFinalAction`
- [SourceVault](https://github.com/transreal/SourceVault) — `SourceVaultIngest`、`SourceVaultMailEnsureLoaded`