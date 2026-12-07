# Issue Tracker

本文件是这个仓库的 issue 约定，供人和其他 agent 阅读。改动会影响所有协作者。

## 票开在哪

- 唯一事实来源：GitHub Issues — https://github.com/12David-bittt/-ASCII/issues
- 不在仓库里另存一份 markdown 票单，不在对话里口头记票。
- 工作区 D:\中西餐 的 DSH deck 后端固定为 github，仓库标识 12David-bittt/-ASCII（见 docs/agents/workspace.yaml）。

## 开工前先确认

任何开票/改票之前，先确认后端可用：

1. 调用 deck_context，要求 preflight.ok = true、repo.refId = 12David-bittt/-ASCII；
2. 不 ok 就先修仓库连接，不要直接写票。

## 票的种类

| kind | 用途 | 父票 |
| --- | --- | --- |
| map | 探索地图：还没想清楚的大方向 | 无 |
| map-ticket | 地图下的探索工单，label 四选一 | map |
| spec | 规格：想清楚了、准备实施的一块工作 | 无 |
| spec-ticket | 规格下的实施票 | spec |
| bug | 缺陷 | 可选挂 map / spec |
| issue | 普通票，兜底 | 可选挂 map / spec |
map-ticket 必须带一个标签：wayfinder:research / wayfinder:prototype / wayfinder:grilling / wayfinder:task。

## 标题写法

格式：区域: 一句话结果。例如 deck: 打通票据链路。标题写要达成什么，不写要做什么动作。

## 状态与流转

- 新建 = open；关闭 = closed。只有人能重开，agent 不重开。
- agent 开工时用 deck_issue_report 上报一次，关闭前再报一次；deck_issue_patch 改内容不等于已上报。
- 关 spec 必须在同一次调用里带收口核对评论，且其下实施票全部关闭。
- 关闭必须写原因：做完了什么、怎么验证的、遗留什么风险。

## 开票要求

一张票至少写清三件事，缺一条就不要开：

1. 目的：为什么要做，谁受益；
2. 验收：怎么算做完，可验证的标准（命令、现象、截图、测试名）；
3. 边界：不做什么，已知风险。

## 提交与分支

- 提交信息引用票号：#12 修复 xxx。
- 一个实施票对应一组提交，不要把多张票混进同一个提交。
- 分支名：feat/12-deck-link 这种形式，票号在前。

## agent 的权限边界

- 可以：读票、建票、改票、加评论、关闭自己建的票。
- 不可以：重开已关闭的票、删除票、改别人的认领、没跑验证就宣称完成。
