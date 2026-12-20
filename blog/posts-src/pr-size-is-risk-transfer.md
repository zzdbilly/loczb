---
title: "1000 行的 PR 不算勤奋，是把风险转给评审者"
description: "把评审成本写成三个乘数：上下文重建 × 文件数、逐行阅读 × 行数、讨论收敛 × 问题数。Google 的工程实践给了上下两个刻度，这篇文章把刻度接成可执行的拆分判据与做法。"
date: 2026-12-20 20:20:00
category: 开发
tags: ["代码评审", "PR", "工程实践", "团队协作"]
read_time: 14
slug: pr-size-is-risk-transfer
---

## 先把评审成本写成一条式子

假设一个具体的早上：评审者打开一个 PR，1000 行，18 个文件，描述里写着「一点重构，加个小功能」。他要做的第一件事不是读，是找入口——哪个文件是主改动，哪些是配套，改完的东西被谁调用。找完才开始读。读完要提问，问完等回复，回复里改了代码，再读一遍改过的片段。

这一串动作可以写成一个加权的和：

**评审成本 = 上下文重建 × 文件数 + 逐行阅读 × 行数 + 讨论收敛 × 问题数**

三个变量是这份改动自己的属性（文件数、行数、评审者提出的问题数），三个乘数是每单位的耗时。式子里还漏了一项：每多一份 PR，就多一次固定开销——读标题和描述、确认这次的目标、跑一遍 CI、等一轮合并。下面把它记作每份 5 分钟。

把假设的系数代进去算一遍。**下文的系数全部是假设值，只为展示式子的结构，不是测量结果**：每文件 2 分钟、每行 0.1 分钟（6 秒一行）、每个问题 4 分钟，固定开销 5 分钟。

| 形状 | 文件 | 行数 | 问题 | 代入 | 合计（分钟） |
|:--|--:|--:|--:|:--|--:|
| 一份 1000 行 | 18 | 1000 | 12 | 5 + 2×18 + 0.1×1000 + 4×12 | 189 |
| 拆成 4 份（5/5/4/4 个文件） | 18 | 4×250 | 3×4 | 20 + 2×18 + 0.1×1000 + 4×12 | 204 |

系数不变时，拆完反而多 15 分钟。文件总数没变、行数总数没变、问题总数也没变，多出来的只是四次固定开销。反对拆 PR 的人算的就是这笔账，这笔账没有算错。

所以「该不该拆」的争论停在行数上没有意义。两种形状的差别只在三个乘数上：它们是不是常数。接下来三节，一节拆一个。每节要回答的都是同一个问题——**这份 PR 变大时，这个乘数是站着不动，还是跟着涨。**

## 第一个乘数：上下文重建，乘以文件数

### 评审者手里没有你脑子里的那份上下文

写代码的人从第一行起就在场：为什么选这个方案、为什么放弃另一个、这个函数上个月改过一次、这一处是按谁的要求做的折中。评审者只在打开 PR 的那一刻进场，他手里只有 diff 和一段描述。

Google 的工程实践文档把这一点写得很直白：

> Keep in mind that although you have been intimately involved with your code from the moment you started to write it, the reviewer often has no context. What seems like an acceptably-sized CL to you might be overwhelming to your reviewer.

同一份文档给的结论是「拿不准就写得比你认为需要的更小」：

> When in doubt, write CLs that are smaller than you think you need to write. Reviewers rarely complain about getting CLs that are too small.

上下文重建不是一次性的开场成本，它是逐文件支付的。每打开一个文件，评审者都要重新回答三个问题：这个文件平时负责什么、这次为什么动它、动完之后谁受影响。

### 一个文件就是一次装载

这三问的答案都不在 diff 里。第一问要去看文件其余部分，第二问要去看描述和其他文件的改动，第三问要去找调用点。哪怕这个文件只改了 20 行，装载的功夫也省不掉。

一个 18 个文件、每个文件改 55 行的 PR，按上面的系数，光上下文重建就是 36 分钟，占了总成本的两成；而如果 18 个文件里有一半只是「跟着接口改一下调用」，评审者却要为每个文件都问一遍「这里为什么改」——这 20 行和主改动的关系，正是要找出来的东西。

### 200 行散在 50 个文件

Google 的原文把文件数当成和行数并列的尺度，单独说了一句：

> There are no hard and fast rules about how large is “too large.” 100 lines is usually a reasonable size for a CL, and 1000 lines is usually too large, but it's up to the judgment of your reviewer. The number of files that a change is spread across also affects its “size.” A 200-line change in one file might be okay, but spread across 50 files it would usually be too large.

这段话里最该记住的是后半句。200 行放在一个文件里可以接受，散在 50 个文件里通常就太大了——同样的行数，成本差了十倍量级，因为式子里乘的是文件数。50 个文件，每个平均 4 行，按每文件 2 分钟算，光装载就是 100 分钟，和读完 1000 行（0.1×1000 = 100 分钟）打平；而这 100 分钟还只是装载，没算读那 200 行和讨论。

这也解释了一个常见误判：很多人觉得「顺手改的几处」不算工作量。在式子里，顺手改的每一处都要单独付一次装载费，而且因为改得零碎，评审者往往看不出这几处之间有什么关系，装载费只会更高。

### 文件之间的因果链让装载变贵

如果 18 个文件是同一件事的 18 个侧面，评审者读第一个文件时就知道自己在找什么；如果这 18 个文件是几件事拼起来的，每个文件的意义都要靠别的文件的 diff 推出来，乘数就从 2 分钟往上涨。

这里没有测量数据，只能给出方向：**一份 PR 里的意图越多，每文件的重建时间越长。** 举个假设的例子：一个 PR 里同时有接口调整、逻辑改动和两处顺手重命名，看「重命名」那个文件的人必须先去读接口调整的 diff，才能确认这个改名没有被写错的地方。这份查找不是白花的，它让第二个乘数也跟着涨了——这就是为什么大 PR 的成本不随行数线性增长。

## 第二个乘数：逐行阅读，乘以行数

### 1000 行不是十个 100 行

行数在式子里是最老实的乘数，但「逐行阅读」不是「扫过去」。读完一行得把它和上一行、和文件里别处、和记忆里的接口对起来，才叫读过。

100 行的改动，评审者能在一口气里记住全部改动；读完的 100 行之后他还有余力回头看前 30 行。1000 行不一样：读到第 800 行的时候，他已经读过了 700 行，前面的细节只剩一个轮廓。这不是意志力的问题，是人一次能同时握住的东西有限。

所以评审者在 1000 行的 PR 上做的往往是另一种阅读：先扫一遍找结构，再挑看起来要紧的地方细读。两种读法的差别不在花的时间，在**读到的东西**。

### 评审者有拒绝的权利

大 PR 的成本不只落在评审者身上，也落在他必须做的选择上。原文明确给了评审者拒绝的权力：

> Note that reviewers have discretion to reject your change outright for the sole reason of it being too large. Usually they will thank you for your contribution but request that you somehow make it into a series of smaller changes.

面对一个太大的 PR，评审者有三条路：硬着头皮读完、请你拆开、或者点通过。第一条最贵，第二条会让改动人重来一遍，第三条最省事——也最危险。

### 漏读的那些行不会消失

第三条路的问题在于，跳过的那部分并没有被消化，只是从评审阶段挪到了别处：合并之后，由测试、由线上、由下一个读这段代码的人去发现。写的人和评审的人都以为它被看过了，这个「以为」就是风险所在。

把这一点放回式子：`逐行阅读 × 行数` 里的行数，应该理解成「被认真读过的行数」。跳过 600 行，写进账本的仍是 1000 行，但成本少算了 60 分钟——这 60 分钟没有省下，它变成了一个敞着的缺口。式子里不会自动出现「未来要还的那部分」，所以用心算去补它很容易：**大 PR 的成本不是按你实际花的时间算，是按你实际读懂的行数算。**

### 行数提高的是覆盖率的缺口

这也是为什么这段文档反复强调「再小一点」而不是「尽量小」。100 行和 300 行都在同一次注意力预算里，覆盖率接近；过了某个长度，覆盖率才开始掉。掉下去的部分是风险的额度，不是省下的时间。

原文没有给这条曲线，本文也不编一条。能给的只有那条纪律：**如果一份 diff 大到你不能保证每一行都被同等地看过，那么它的「成本」就该按未覆盖的比例重新估。**

## 第三个乘数：讨论收敛，乘以问题数

### 一个问题可以作废一批评论

前两个乘数都是「读」的成本，第三个是「谈」的成本。评审者在 diff 上落了 12 条意见，作者回了 12 条，其中 3 条需要改代码，改完再读改过的那几个 hunk——这一圈下来，按每个问题 4 分钟算，是 48 分钟，占 1000 行那份总成本（189 分钟）的四分之一。

真正的麻烦在于问题之间并不独立。假设评审者问了一句：「日期格式为什么在渲染层判断，不在解析的时候统一成时间对象？」——这一句是冲着整体的。它一提出来，后面那七八条关于某个特定分支怎么判断的意见，大半就失去了意义：如果改到解析层，那些分支根本不会存在。一轮讨论过去，作者改的是基础结构，前面那批局部意见作废重来。

这种情况在 100 行的改动里很少发生，因为它通常只有一个层次，评审者能一眼看全。到了 1000 行，评审者看不到全貌，只能先提局部问题、边读边问；等他读完、看明白结构，早期提的问题已经发出去了。**问题数随「需要几轮才能看全」增长，而这跟行数并不成正比，是跟着层次数走的。**

### 问题数跟意图数走，不跟行数走

两份都是 300 行的 PR，问题数可能差出好几倍。一份是把某段逻辑原样搬到新文件、改一个函数名，评审者看完只会说「没问题」；另一份是三处行为改动叠在一起，每处都要确认边界条件，问题就一个接一个。

所以第三个乘数真正乘的不是「评审者的意见数」，是「**让人看不懂的地方数**」。把这些地方在 PR 里摆清楚，等于直接砍掉这个乘数：一份 PR 只讲一件事，评审者看完一处就能确认一处；几件事混在一起，每一处都要靠猜上下文。

### 每轮回复都要重读

讨论的成本落在每次回复之后必须做的事上，不在对话框里的字数：作者改了代码，评审者要重读那段 diff，还要确认改动没有波及别的地方。一轮往返 = 一个问题 + 一次重读。如果问题牵涉结构，重读的范围就从「那个 hunk」变成「那一片」。

这条与第一个乘数连在一起：结构性的问题会牵动多个文件，而文件数又是一笔装载费。一个「这个方向对不对」的问题，代价可能是几分钟，也可能是半小时。这也是为什么大 PR 的评审常常拖到第二周——不是人不在，是每一轮都要重来一遍。

### 三个乘数一起回头算

把三节说的合起来：Intent 越多，上下文重建越贵（每文件从 2 分钟变 3 分钟）；同一份 diff 里记着几件事，每行读得越慢（0.1 分钟变 0.13 分钟）；结构性的问题作废一批局部评论，每个问题的收敛更贵（4 分钟变 6 分钟）。用同一组假设重算：

| 乘数（假设） | 大 PR | 拆成 4 份 | 差在哪 |
|:--|--:|--:|:--|
| 上下文重建 | 3 分钟/文件 | 2 分钟/文件 | 一个文件为什么改，要靠别的文件推 |
| 逐行阅读 | 0.13 分钟/行 | 0.1 分钟/行 | 一份 diff 里同时记着几条意图 |
| 讨论收敛 | 6 分钟/问题 | 4 分钟/问题 | 一个总问题作废一批局部评论 |
| 合计（含固定开销） | 5 + 54 + 130 + 72 = 261 | 20 + 36 + 100 + 48 = 204 | 差 57 分钟，约 28% |

拆完之后贵的那 15 分钟固定开销还在，但它被三个乘数的回落覆盖掉了。**要不要拆，就是看乘数回落的幅度能不能盖住固定开销**——这也意味着，如果一份 PR 本来就只有一件事、意图清楚，拆它只会白付固定开销。判据不该是行数。

## 拆 PR 的四条判据

下面四条按顺序问，前一条答完通常就不用问了。它们都能在提交前用几分钟自查完。

### 判据一：一句话说不完

先试着给这个 PR 写一行标题。写出来是「抽出 frontmatter 解析函数」就是一件事；要写成「抽出解析函数，并且支持带秒的日期，顺手修了报错信息」就是三件事。

Google 的原文对「合适的大小」给的定义就是这个：

> In general, the right size for a CL is one self-contained change.

「自包含」的意思是：它能被单独描述、单独理解、单独验证。需要靠「另外那部分」才能讲清楚的改动，就已经不是一份了。

### 判据二：行数或文件数碰到线

原文给的刻度是两个点，不是一个硬门槛：100 行通常合理，1000 行通常太大；200 行集中在一个文件可能没问题，散在 50 个文件通常就太大。它特意声明没有硬性规则：

> There are no hard and fast rules about how large is “too large.”

本文把这两个点接成一条自己用的提示线：**超过 400 行，或者超过 10 个文件，就停下来看一眼。** 这不是规矩，是提醒——到线了不代表必须拆，但到线了还没数过意图数，就有点说不过去。线放在 400 而不是 100，是因为 100 行是「放心写」的量级，日常改动到不了这么小；线放在 10 个文件，是因为文件数是独立的乘数，哪怕总共只有 200 行。

### 判据三：回滚只能整份回滚

问一句：如果合入之后发现有一半不对，我能不能只退那一半？答不出来，说明这个 PR 里压着几件可以独立成立的事。

这条判据比前两条更贴近日常：线上要回滚时，你有的动作是 `git revert` 一个提交。如果一份 PR 里同时有「接口改名」和「新逻辑」，revert 掉会把两件事一起退掉；而退回新逻辑时，接口改名可能正是别的改动需要的。**回滚单位应该等于意图单位**，这条比行数更有实操价值。

### 判据四：重构夹在行为变化里

把一段代码搬家、改名、抽函数，与改变它的行为，是两件事。原文的立场很明确：

> It's usually best to do refactorings in a separate CL from feature changes or bug fixes. For example, moving and renaming a class should be in a different CL from fixing a bug in that class. It is much easier for reviewers to understand the changes introduced by each CL when they are separate.

理由就在前三个乘数里：一份混合的 diff 里，评审者分不清某一行是「搬过来时顺手改的」还是「有意改的行为」。reshape 的 diff 里混进一行逻辑变化，是最容易被漏过的东西——因为它藏在几百行「看着都一样」的移动里。

边界也要给全，原文紧接着说了小清理可以夹带：

> Small cleanups such as fixing a local variable name can be included inside of a feature change or bug fix CL, though. It's up to the judgment of developers and reviewers to decide when a refactoring is so large that it will make the review more difficult if included in your current CL.

一个局部变量改名可以夹带，因为它不改变读者理解 diff 的方式；一次跨十个文件的重命名不行，因为它会让真正的逻辑变化无处可寻。

### 判据之外的两条例外

原文还列了两种「大改动没那么糟」的情况。一条是删除整个文件：「You can usually count deletion of an entire file as being just one line of change」，因为评审者不需要花时间逐行看它，只要确认「这个文件确实可以删」。另一条是由可信工具生成的自动重构产物：评审者的工作从逐行读到确认意图，所以可以更大一些。

这两条背后是同一个道理：**成本取决于评审者对每一行的「看不看得完、要不要判断」，不取决于行数本身。** 一篇 1000 行的机械重命名，可能比 300 行手写逻辑便宜。

## 按提交意图拆，不按文件拆

### 按目录拆出来的中间状态

最常见的拆法是按文件分：「前端这些文件一份，后端这些文件一份」。这样拆出来的两份 PR，单独看都过不了编译：调用方和后端接口分在两个 PR 里，先合哪个都错。

按文件类型或按目录拆，还有一个更隐蔽的问题：两份都能编译，但**中间状态的行为是错的**。比如第一份把旧的判断逻辑删了，第二份才补上新的；两份各自评审时看着都合理，只有按顺序合起来的那段时间里，系统在跑一个半成品。

### 先送一份纯重构

如果一份大改动必须先搬东西才能改逻辑，原文的建议是先把搬家单独送审：

> Before writing a large CL, consider whether preceding it with a refactoring-only CL could pave the way for a cleaner implementation. Talk to your teammates and see if anybody has thoughts on how to implement the functionality in small CLs instead.

纯重构的 PR 有一个好处：评审者只需要确认「搬完之后行为没变」，不需要理解新逻辑。这一份通常问题最少，合进去也最快，后面的逻辑改动会因此变小——这是把一个大 PR 拆开时最自然的起手式。

### 接口先行，两边并行评审

原文给的另一种切法顺着依赖关系走：先送协议定义，再送使用方。

> For example: you send off one CL for modifications to a protocol buffer and another CL for changes to the code that uses that proto. You have to submit the proto CL before the code CL, but they can both be reviewed simultaneously. If you do this, you might want to inform both sets of reviewers about the other CL that you wrote, so that they have context for your changes.

两个要点值得抄下来：一是有依赖的两份**可以同时评审**，只要合并顺序对；二是要在两份描述里互相点名，否则两边评审者都看不到全貌。

### 横向分层与纵向切片

原文列了两种正交的切法。横向按层切：协议层一份、服务层一份、客户端一份，每层内部完整，层与层之间靠接口隔开；纵向按功能切片：一个功能把各层都走通，从头到尾自包含，可以和另一个功能并行做。

两种都对，选择取决于你手上有几条线、几个人：横向切适合层与层之间接口清楚、可以并行开工；纵向切适合需求能拆成互不相干的小功能，每个人把自己的那条走完。它们的共同点还是那句话——**每一份都是一个能说清楚、能单独验证的意图。**

### 测试跟着逻辑走

拆的时候最容易做错的一件事，是把测试拆出去单独成一份，或者干脆把测试裁掉来凑行数。原文明确反对：

> CLs should include related test code. Remember that smallness here refers the conceptual idea that the CL should be focused and is not a simplistic function on line count.

「小」指的是概念上的聚焦，不是行数上的抠。加逻辑的那份 PR 应该带着验证这个逻辑的测试；纯重构的那份如果原测试已经覆盖了行为，可以不带新测试，但要说清楚是靠哪些既有测试保证行为不变。

一样的道理也适用于「把测试挪到单独的 PR」：那是引入新依赖，不是拆分——第一份没有测试的保护，评审者只能靠读来确认它对不对。

## 从 1000 行到一个序列：具体怎么做

### 先量三个数

动手前先让脚本把数报出来。放一份在 `scripts/` 里，提 PR 之前跑：

```bash
#!/usr/bin/env sh
# scripts/pr-size.sh —— 量三个数：行数、文件数、最大的一处
# 用法：sh scripts/pr-size.sh [base]    默认 base = main
base="${1:-main}"
git diff --numstat "$base...HEAD" | grep -Ev 'lock\.(json|ya?ml)$' | awk '
    $1 != "-" { add += $1; del += $2; files += 1
                if ($1 + $2 > max) { max = $1 + $2; big = $3 } }
    END {
        total = add + del
        printf "文件 %d 个，新增 %d，删除 %d，合计 %d 行；最大一处 %s（%d 行）\n", \
               files, add, del, total, big, max
        if (total > 400) print "提示：超过 400 行，先数一遍意图数再决定要不要拆"
        if (files > 10)  print "提示：超过 10 个文件，逐个问一句「这个文件为什么改」"
    }'
```

跑出来大概是这样：

```text
$ sh scripts/pr-size.sh main
文件 18 个，新增 780，删除 220，合计 1000 行；最大一处 src/render.py（604 行）
提示：超过 400 行，先数一遍意图数再决定要不要拆
提示：超过 10 个文件，逐个问一句「这个文件为什么改」
```

两点要说明：脚本把整文件的删除也计入了删除行，而原文说整文件删除可以算一行，所以真遇到大量删文件时要人工看一眼；带空格的路径在 awk 里会被截断，只影响显示的「最大一处」，不影响合计。lockfile 之类的生成物已经剔掉，否则行数会被序言文件吃掉。

把三个数代进式子，也能当个快速估算：

```python
# 把三个数代进式子，估一次评审要花多少分钟（系数按自己团队改）
def review_cost(files, lines, questions, a=2.0, b=0.1, c=4.0, overhead=5.0):
    return overhead + a * files + b * lines + c * questions

review_cost(18, 1000, 12)   # 189.0   一份 1000 行
review_cost(5, 250, 3)      # 52.0    拆开后的其中一份（5 个文件）
```

### 在工作区上按意图切

假设大分支叫 `feat/whole`，里面的改动混在一次提交里。要按意图重切成三份，最省事的路径是先把最终状态铺到工作区，然后一 hunk 一 hunk 地挑：

```bash
git branch feat/whole                 # 给原来那份留个指针，随时能对照
git switch -c feat/part-1 main
git checkout feat/whole -- .          # 把大分支的最终状态铺到工作区
git reset                             # 取消暂存，改动留在工作区
git add -p                            # 只暂存属于第一个意图的 hunk
git commit -m "refactor: 抽出 parse_frontmatter()（1/3）"
```

`git add -p` 会逐块问你要不要暂存。按意图挑，判断标准就是前面那四条：这一块删掉之后，这份 PR 还成立吗？不成立就留在下一份里。

第一份提交完，继续：

```bash
git add -p                            # 继续暂存第二个意图，剩下的留给第三份
git commit -m "feat: 解析 date 时接受 HH:MM:SS（2/3）"
git add -A                            # 剩下的全部属于第三个意图
git commit -m "fix: 解析失败时报出行号（3/3）"
git diff feat/whole --stat            # 应该没有任何输出
```

最后一行是必须做的核对：三份加起来的工作区，要和原来那份一模一样。有输出就说明哪一块漏了或者多改了。

### 把前一份变成后一份的基

三份之间如果是依赖关系（先有函数、再有调用、再有错误处理），把它们叠起来比各自从 `main` 拉分支更好审：

```bash
git switch -c feat/part-2 feat/part-1          # 第二份的基是第一份
git add -p && git commit -m "feat: 解析 date 时接受 HH:MM:SS（2/3）"
gh pr create --base feat/part-1 --head feat/part-2 --draft \
  --title "feat: 解析 date 时接受 HH:MM:SS（2/3，依赖 1/3）"
```

`--base` 指向上一份，GitHub 的 diff 就只显示这一份新增的部分；合并时按 1→2→3 的顺序。如果几份之间**没有**依赖（比如接口层和调用层可以并行评审），就从 `main` 各拉一个分支，两边同时评，只要规定好合并顺序——这正是原文说的「可以同时评审，但要先合哪份」。

如果原来那个大分支上已经有五六个混在一起的提交，先重排再拆：

```text
$ git rebase -i main
pick   a1b2c3d  refactor: 抽出 parse_frontmatter()
pick   e4f5g6h  feat: 支持 HH:MM:SS
pick   i7j8k9l  fix: 报错带行号
```

顺序理成「重构 → 行为 → 修补」，再按上面的办法逐份提交。顺序错了的话，中间那份要么编译不过，要么行为是错的。

### 描述里写清阅读顺序

拆完还需要在每一份的描述里交代上下文，否则评审者看到的只是三份孤立的 diff：

```markdown
拆分：3 份，按合并顺序

1. #101 refactor: 抽出 parse_frontmatter()（行为不变，测试不变）
2. #102 feat: 解析 date 时接受 HH:MM:SS（依赖 #101）
3. #103 fix: 解析失败时报出行号（依赖 #102）

阅读顺序同编号。每份都能独立通过 CI，并单独回滚。
#103 合入后整棵树与拆分前的分支一致（已用 git diff 核对）。
```

这份描述本身就是「一句话说完」的练习题：如果第 2 条的括号里要写「依赖 #101，但 #101 里有一个函数名要改」，说明依赖没拆干净。

### 拆完核对：最后一份的树要等于原来那份

推之前用两条命令收尾：

```bash
git rev-parse feat/part-3^{tree} feat/whole^{tree}   # 两个哈希应该完全相同
git log --oneline main..feat/part-3                   # 三个提交，各对一个意图
```

树哈希相同，说明拆的过程没有改动任何内容，改的只是「怎么分组」；三个提交各自能说清楚，说明分组是对的。这一步做完，还可以顺手跑一遍构建与测试，确认每一个中间提交都站得住。

### 放进 CI 当提示

如果不想每次靠自觉，可以把它做成一条只提示不拦截的 CI 检查：

```yaml
# .github/workflows/pr-size.yml —— 只提示，不拦人
name: pr-size
on: [pull_request]
jobs:
  size:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - run: |
          base="origin/${{ github.base_ref }}"
          git diff --numstat "$base...HEAD" \
            | grep -Ev 'lock\.(json|ya?ml)$' \
            | awk '{ a+=$1; d+=$2; f+=1 } END { printf "files=%d lines=%d\n", f, a+d }'
```

建议只打印进日志或 step summary，不设成硬性失败。行数不是硬规则，工具也不该假装它是——它只负责把数摆到评审者眼前。

## 拆完的代价

### 多一次评审，多一轮等待

拆成四份，换来的是四轮完整的流程：

| 项目 | 一份 1000 行 | 拆成 4 份 |
|:--|--:|--:|
| 评审轮次 | 1 | 4 |
| CI 跑的次数 | 1 | 4 |
| 合并动作 | 1 | 4 |
| 可单独回滚的单位 | 1 | 4 |
| 中间状态要能站住 | 不需要 | 每一份都要 |

多出来的等待是真实成本。原文对此没有回避，它给的对策是不让等待阻塞你：写完第一份就送出去，然后立刻在它上面写第二份；或者同时准备几个项目、找可以立刻响应的评审者、做线下评审或结对。原文的写法是：

> If you write a small CL and then you wait for your reviewer to approve it before you write your next CL, then you're going to waste a lot of time. So you want to find some way to work that won't block you while you're waiting for review.

还有一条更省事的：如果这个改动本来就该拆，一开始就写小，比写完再拆便宜。原文直接说了这一点——写好之后再拆可以是「a lot of work」，还可能要花很多时间跟评审者争论为什么这份大改应该被接受；「It's easier to just write small CLs in the first place.」

### 依赖链上的每一份都得能站住

拆成有依赖的几份之后，每一份合入之后系统都必须是好的：

> If you have several CLs that depend on each other, you need to find a way to make sure the whole system keeps working after each CL is submitted.

这不是形式主义。第一份合入到第二份合入之间，线上跑的是中间状态；这段时间里如果有别的改动合进来，它面对的就是这个半成品。拆的时候如果做不到「每一份都完整」，那就先别拆，把顺序重排——或者承认这份必须一次合。

### 接口在评审里改了，后面全要跟着动

拆成链之后，第一份的接口是最脆的：评审者可能说「这函数名不对」「这个参数不该在这儿」。第一份一改，后面几份全部要 rebase、全部要重跑测试。越靠前的接口越要先送出去，让它先被拍过；把依赖最深的接口放在最后一份，等它进评审时前面几份已经合了，改起来就是重做。

这也是为什么很多人试过一次拆分就放弃：拆的代价不在于多写几个描述，在于**依赖链上任何一环被返工，后面的都要跟着走**。所以顺序要按「谁最不确定」来排，而不是按「谁最基础」——不确定的先送。

### 写完再拆比一开始就写小贵

回到那个式子，拆分的固定开销从第一份就开始了，而拆本身的工作量（重排 hunk、修中间状态、重写描述、等待）是额外的一笔。这一笔只在你已经写完一大坨之后才出现；如果一开始就按意图提交，它几乎是零。

所以真正可操作的，不是「以后要拆」，是下面这个顺序：**动手前先想清楚这次有几个意图，每个意图对应的提交和测试是什么；写的时候就按这个顺序提交。** 大 PR 的问题，往往不是拆分本身难，是拆得太晚。

### 确实必须大的时候

原文说「必须大」的情况非常罕见——「Sometimes you will encounter situations where it seems like your CL has to be large. This is very rarely true.」如果试过拆、确实拆不动，它给的最后一条路是提前和评审者打招呼：

> If all of these options fail (which should be extremely rare) then get consent from your reviewers in advance to review a large CL, so they are warned about what is coming. In this situation, expect to be going through the review process for a long time, be vigilant about not introducing bugs, and be extra diligent about writing tests.

提前说清楚，评审者可以空出一整块时间、可以找第二个人一起看；代价是你要预期这次评审会很久，并且要把测试写得更细。这比「直接发过去，指望对方硬读」要诚实，也比寄希望于对方点通过要安全。

## 一份 PR 的大小，是你留给评审者的阅读预算

作者写这份 PR 时，脑子里装着全部上下文：为什么这么改、哪些地方是折中、哪些是顺手。评审者打开 PR 时，这些东西一样都没有。两者之间的差额，就是 PR 大小真正在量的东西——**1000 行本身不是勤奋，它只是把「读懂这份改动」的成本从作者这边，挪到了没有上下文的那个人那边。**

这份成本可以被看见。三个数：文件数、行数、问题数；三条判据：一句话说不完、碰到线、回滚只能整份；两个做法：按意图拆、先送重构。每一条都能在提交前用几分钟做完。

下次提 PR 之前，先跑一遍那个脚本，把三个数写在自己的记录里。如果行数过了 400、文件过了 10，先别提交，写下这个 PR 的标题——如果标题里出现了「并且」，就回去拆。拆完的代价是多一轮评审；不拆的代价，是让评审者在一份没有上下文的长 diff 里替你承担漏看的风险。
