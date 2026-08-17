# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

黑启动组网这块出问题了，麻烦帮我修一下，这是现场调度直接用的接口。

规程：黑启动建立孤岛的瞬间，储能刚做完电压源自建，出力余量很小，
所以只有保安负荷（医院、供水这类 critical）可以带着，其余等级的负荷全部先切除，之后再按储能余量逐级恢复。

复现（服务默认监听 :56574）：
1. POST /plans 建一个计划，负荷四条：hospital(critical)、feeder-1(level_1)、feeder-2(level_2)、parks(level_3)
2. POST /plans/{id}/initiate、POST /plans/{id}/form-storage 正常走完
3. GET /plans/{id} 看一眼，四条负荷都是 "status":"connected"
4. POST /plans/{id}/form-island 建立孤岛 → 200
5. 再 GET /plans/{id}：
   hospital  connected（对）
   feeder-1  connected（不对，level_1 应该已经被切）
   feeder-2  connected（不对，level_2 应该已经被切）
   parks     shed（对）
6. 顺手 POST /plans/{id}/loads/feeder-2/shed → 返回 200，说明服务端确实还认为它是带电的（预期 409，已经切除的负荷不能再切）

现场影响：组网瞬间储能要同时扛 level_1 和 level_2，SOC 掉得很快，几分钟就压到保护阈值，
然后医院那条 critical 反而跟着一起风险；调度台上的负荷状态也和现场开关实际位置不一致。

期望：孤岛建立完成后，只有 critical 负荷保持 connected，level_1 / level_2 / level_3 都是 shed；
对已经切除的负荷再执行切除应当被拒绝（409）。恢复、暂停/恢复、并网这些既有流程行为不变。

请修复，修复后 go test ./... -count=1 要全绿。

## 含 Bug 版本

- 仓库：11DingKing/go-eb409f-t013-01
- 仓库地址：https://github.com/11DingKing/go-eb409f-t013-01.git
- parent SHA：82e23ea4f9e84fc9b95209647b5c22935660dbef

## 复现步骤

```bash
git clone -- https://github.com/11DingKing/go-eb409f-t013-01.git bug-repro
cd bug-repro
git checkout --detach 82e23ea4f9e84fc9b95209647b5c22935660dbef
go test ./internal/domain/ -run "^TestBlackStartPlanLifecycle$|^TestShedAlreadyShed$|^TestPauseAndResume$" -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/domain/ -run "^TestBlackStartPlanLifecycle$|^TestShedAlreadyShed$|^TestPauseAndResume$" -count=1 -v
=== RUN   TestBlackStartPlanLifecycle
    blackstart_test.go:71: connected loads = [{hospital Hospital critical connected} {feeder-1 Feeder 1 level_1 connected} {feeder-2 Feeder 2 level_2 connected}], want only hospital
--- FAIL: TestBlackStartPlanLifecycle (0.00s)
=== RUN   TestShedAlreadyShed
    blackstart_test.go:124: err = <nil>, want ErrNotConnected
--- FAIL: TestShedAlreadyShed (0.00s)
=== RUN   TestPauseAndResume
    blackstart_test.go:161: restore: load already connected
--- FAIL: TestPauseAndResume (0.00s)
FAIL
FAIL	ejina-microgrid/internal/domain	0.055s
FAIL

```

stderr：

```text
(empty)
```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/domain/ -run "^TestBlackStartPlanLifecycle$|^TestShedAlreadyShed$|^TestPauseAndResume$" -count=1 -v
=== RUN   TestBlackStartPlanLifecycle
    blackstart_test.go:71: connected loads = [{hospital Hospital critical connected} {feeder-1 Feeder 1 level_1 connected} {feeder-2 Feeder 2 level_2 connected}], want only hospital
--- FAIL: TestBlackStartPlanLifecycle (0.00s)
=== RUN   TestShedAlreadyShed
    blackstart_test.go:124: err = <nil>, want ErrNotConnected
--- FAIL: TestShedAlreadyShed (0.00s)
=== RUN   TestPauseAndResume
    blackstart_test.go:161: restore: load already connected
--- FAIL: TestPauseAndResume (0.00s)
FAIL
FAIL	ejina-microgrid/internal/domain	0.001s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

定向复现命令在修复前失败、修复后通过（exit 0）。
form-island 完成后只有 critical 负荷保持 connected，level_1 / level_2 / level_3 均为 shed。
对已切除负荷再次执行切除返回冲突（409，not connected）。
负荷恢复、暂停/恢复、begin-reconnect / complete-reconnect 等既有流程行为不变。
go test ./... -count=1 -timeout=300s 与 go test -race ./... -count=1 -timeout=600s 全绿。
go build ./...、go vet ./... 通过，gofmt -l . 无输出。
只修改生产代码；不得新增、删除、改写或跳过任何 *_test.go 中的测试与断言。
linux/amd64 与 linux/arm64 两个架构上结果一致。
