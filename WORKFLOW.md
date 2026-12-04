# 译戈训练与进度管理
## 每日闭环
1. 确认学习者为译戈，读取 STATUS、ACTIVE、REVIEW、SKILLS，检查 JST 到期条目；先恢复未完成会话。
2. 根据计划和实际时间选择 standard(30)、short(10)、extended(60) 或 diagnostic/mock。明确今天目标、题量；不要求每天都完成全部模块。
3. 逐组发题，学习者答后才批改；标记答对但猜测/提示后答对。听力仅真实音频。
4. 优先处理到期复习，新增错题和词汇。记录正确数、总数、独立作答数、时间；翻译和选择题成绩分别记，不混算。
5. 学习者完成或暂停时同步记录；暂停只更新 ACTIVE 以及实际已发生的复习事件（不重复记），完成时汇总一次日志、更新 STATUS 和技能。使用同一 session_id；不因跨日更换 ID。
6. 训练结束报告下一次动作与同步状态。

## ID 和字段规范
- session_id: Y-D000-A/B/C 诊断；Y-D001 起主线实际完成顺序编号；Y-X001 补充；Y-M001 模拟；Y-O001 正式考试。
- item_id: Y-V0001（词汇）、Y-G0001（语法）、Y-L0001（听力）、Y-R0001（阅读）、Y-T0001（表达）；查重后递增。
- 日期 JST YYYY-MM-DD；空字段表示未知/不适用，0 表示真实零；CSV UTF-8、带逗号或引号的字段必须规范转义。
- 评分：独立正确=correct；猜中=guess；提示后=assisted；错误=wrong；未答=blank。guess/assisted 不能证明掌握。
- 错因标签：VOC（词汇），GRAM（语法），COLL（搭配），SOUND（辨音），SPEED（速度），DETAIL（细节），PARA（同义），INFER（推断），STRATEGY（策略），CARELESS（粗心），UNKNOWN。
- 会话结果：completed / partial；completed 只在确认训练完成时写入 SESSIONS.csv；中断主要留 ACTIVE，最终放弃可记录 partial 但不推进主线编号（下一次继续相同主线 ID，若需新会话使用后缀 -R1）。
- 成绩记录 type: official / mock / diagnostic；换算来源不明时 scaled_L/R/total 留空。

## 间隔复习（日期从实际复测日起计算）
新增条目：stage=0，due=次日，status=active。独立正确后 stage+1，对应间隔：stage1=3天、2=7天、3=14天、4=30天、5=60天；stage5 的60天复测通过后 status=mastered，due 留空，仍可抽检。错误/猜测/提示后答对：stage=0，次日复习，lapses+1。首次新增不计复测通过。当天重复纠正可记练习但不能推进 stage。
到期条件 active 且 due<=今天。优先逾期、反复错误、核心知识。短模式先复习至少3项（若不足则全部）；不复习不得把 due 顺延。每次复测写 REVIEW_EVENTS.csv；幂等 event_id=session_id:item_id:attempt_number，同一日有效升阶最多一次。遇到退步重新激活 mastered 条目。
复习题用新语境，避免只背选项字母；词汇考主动回忆和搭配，听力换音频，阅读换材料。

## 能力矩阵
U=未测，1=认识但不稳定，2=有提示能用，3=独立稳定（至少2组不同新题≥80%，累计≥10题），4=迁移稳定（至少两次跨日新题≥90%，累计≥20题并经过至少7天间隔，相关题型满足限时目标）。不得用单个正确答案升到3/4；实际证据记录题数、日期、会话ID和正确率；出现退步可降级。听力无音频为U或维持原级，不升级。

## 文件职责与一致性
STATUS 是入口和摘要；PLAN 为路线；SKILLS 是知识证据；REVIEW 是最新复习状态；REVIEW_EVENTS 为不可覆盖的历史；ERRORS 为错因日志；SESSIONS 为完成/结束记录；SCORES 为独立成绩；ACTIVE 为恢复点；DECISIONS 为变更记录。
同次同步前检查：learner_id=yige，ID唯一，复习事件与条目一致，主线计数与日志一致，ACTIVE状态与STATUS一致。未获同意的公开个人成绩不写入。若无法联网或写失败，输出待提交变更供下次恢复，不声称已保存。
