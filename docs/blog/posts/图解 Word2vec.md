---
title: 图解 Word2vec
authors:
  - Tinker
tags:
  - Word2vec
  - 词嵌入
  - Word Embedding
  - NLP
  - 自然语言处理
  - 机器学习
  - 深度学习
categories:
  - 翻译
  - 人工智能
date: 2026-12-28 23:20:00
---

来源：[The Illustrated Word2vec](https://jalammar.github.io/illustrated-word2vec/)

![Word2vec](https://static.cyub.vip/images/202612/word2vec.png)

> “万物之中皆有一种模式，它是我们宇宙的一部分。它拥有对称、优雅与优雅——这些品质，你总能在一个真正的艺术家所捕捉到的事物中找到。你可以在四季更迭中找到它，在沙粒沿着山脊流淌的方式中找到它，在木馏油灌木的枝丛或其叶片的纹路中找到它。
>
> 我们在生活与社会中努力复制这些模式，寻找那些令人安心的节奏、舞蹈与形态。然而，在追寻终极完美的过程中，也可能看到危险。显然，终极的模式蕴含着自身的固化。在这样的完美之中，万物都走向死亡。” ——《沙丘》（1965）

我觉得“嵌入（embedding）”这个概念，是机器学习里最迷人的想法之一。如果你用过 Siri、Google 助理、Alexa、Google 翻译，甚至是智能手机键盘上的“下一个词预测”功能，那你很可能已经受益于这个已经成为自然语言处理（NLP）模型核心的想法。过去几十年里，在神经模型中使用嵌入已经取得了长足的进展（近期的进展包括语境化词嵌入，进而催生了 [BERT](https://jalammar.github.io/illustrated-bert/) 和 GPT2 这类顶尖模型）。

Word2vec 是一种高效创建词嵌入的方法，自 2013 年就已出现。但除了作为一种词嵌入方法的实用价值之外，它的一些概念也被证明在构建推荐引擎、理解序列数据方面行之有效，甚至被用在商业性的、与语言无关的任务中。[Airbnb](https://www.kdd.org/kdd2018/accepted-papers/view/real-time-personalization-using-embeddings-for-search-ranking-at-airbnb)、[阿里巴巴](https://www.kdd.org/kdd2018/accepted-papers/view/billion-scale-commodity-embedding-for-e-commerce-recommendation-in-alibaba)、[Spotify](https://www.slideshare.net/AndySloane/machine-learning-spotify-madison-big-data-meetup) 和 [Anghami](https://towardsdatascience.com/using-word2vec-for-music-recommendations-bb9649ac2484) 等公司，都从 NLP 领域挖出了这块精巧的“机器部件”，并将其投入生产，用以赋能新一代推荐引擎。

在这篇文章里，我们会一起梳理嵌入的概念，以及用 word2vec 生成嵌入的机制。不过，让我们先从一个例子入手，熟悉一下用向量来表示事物。你知道吗？一个包含五个数字的列表（也就是一个向量），竟能表达出你性格的那么多信息。

<!-- more -->

# 性格嵌入：你是什么样的？

> “我赐予你沙漠变色龙，它那融入背景的本领，会告诉你关于生态学的根源与个人身份之基石所要知道的一切。” ——《沙丘之子》

在 0 到 100 的尺度上，你的内向/外向程度是多少（0 代表极度内向，100 代表极度外向）？你有没有做过 MBTI 这类性格测试——或者更好的，做过[大五人格特质（Big Five Personality Traits）](https://en.wikipedia.org/wiki/Big_Five_personality_traits)测试？如果你还没做过，这些测试会问你一系列问题，然后在若干维度上给你打分，内向/外向就是其中之一。

![大五人格测试结果](https://static.cyub.vip/images/202612/big-five-personality-traits-score.png)

*大五人格特质测试结果的示例。它确实能告诉你很多关于你自己的信息，而且已被证明在[学业](http://psychology.okstate.edu/faculty/jgrice/psyc4333/FiveFactor_GPAPaper.pdf)、[个人](https://onlinelibrary.wiley.com/doi/abs/10.1111/j.1744-6570.1999.tb00174.x)与[职业成功](https://www.massgeneral.org/psychiatry/assets/published_papers/soldz-1999.pdf)方面具有预测能力。[这里](https://projects.fivethirtyeight.com/personality-quiz/)可以找到你的测试结果。*

假设我在内向/外向这一维度上得了 38/100 分。我们可以这样把它画出来：

![内向/外向 38 分](https://static.cyub.vip/images/202612/introversion-extraversion-100.png)

我们把范围换成 -1 到 1：

![改为 -1 到 1](https://static.cyub.vip/images/202612/introversion-extraversion-1.png)

只凭关于一个人的这一条信息，你觉得你对他的了解程度如何？不怎么样。人是复杂的。所以，让我们再加上一个维度——测试中另一个特质的得分。

![两个特质](https://static.cyub.vip/images/202612/two-traits-vector.png)

*我们可以把这两个维度表示为图上的一个点，或者更好，表示为一个从原点到该点的向量。我们拥有处理向量的强大工具，它们很快就会派上用场。*

我故意隐藏了我们在画的是哪两个特质，好让你习惯“不知道每个维度代表什么、却依然能从一个人性格的向量表示中获取大量信息”这件事。

现在我们可以说，这个向量部分地代表了我的性格。这种表示的用处，在你想要拿另外两个人跟我比较时就体现出来了。假设我被一辆 `bus`（公交车）撞了，需要找一个性格相似的人来顶替我。在下面这张图里，两个人中谁跟我更相似？

![谁更像我？](https://static.cyub.vip/images/202612/personality-two-persons.png)

在处理向量时，一种常用的计算相似度的方法是[余弦相似度（cosine similarity）](https://en.wikipedia.org/wiki/Cosine_similarity)：

![余弦相似度](https://static.cyub.vip/images/202612/cosine-similarity.png)

*<span>1 号人物</span>在性格上与我更相似。指向相同方向的向量（长度也起一定作用）具有更高的余弦相似度分数。*

不过，两个维度仍然不足以捕捉人与人之间差异的足够信息。几十年的心理学研究得出了五个主要特质（以及大量子特质）。所以，让我们在比较中把五个维度都用上：

![五个维度](https://static.cyub.vip/images/202612/big-five-vectors.png)

五个维度带来的问题是，我们失去了在二维空间里画漂亮小箭头的能力。这是机器学习中的一个常见挑战：我们经常不得不在高维空间中思考。好消息是，余弦相似度依然有效。它对任意数量的维度都适用：

![任意维度的余弦相似度](https://static.cyub.vip/images/202612/embeddings-cosine-personality.png)

*余弦相似度对任意数量的维度都有效。这些分数要好得多，因为它们是基于对被比较事物更高分辨率的表示来计算的。*

在这一节结束时，我希望我们能得出两个核心思想：

1. 我们可以把人（以及事物）表示为数字向量（这对机器来说太棒了！）。
2. 我们可以轻松地计算向量之间有多相似。

![本节小结](https://static.cyub.vip/images/202612/section-1-takeaway-vectors-cosine.png)

# 词嵌入

> “词语的馈赠，是欺骗与幻觉的馈赠。” ——《沙丘之子》

有了这样的理解，我们就可以继续去看一些训练好的词向量示例（也叫词嵌入），并开始观察它们的一些有趣性质。

这是单词 “king”（国王）的一个词嵌入（在维基百科上训练的 GloVe 向量）：

` [ 0.50451 , 0.68607 , -0.59517 , -0.022801, 0.60046 , -0.13498 , -0.08813 , 0.47377 , -0.61798 , -0.31012 , -0.076666, 1.493 , -0.034189, -0.98173 , 0.68229 , 0.81722 , -0.51874 , -0.31503 , -0.55809 , 0.66421 , 0.1961 , -0.13495 , -0.11476 , -0.30344 , 0.41177 , -2.223 , -1.0756 , -1.0783 , -0.34354 , 0.33505 , 1.9927 , -0.04234 , -0.64319 , 0.71125 , 0.49159 , 0.16754 , 0.34344 , -0.25663 , -0.8523 , 0.1661 , 0.40102 , 1.1685 , -1.0137 , -0.21585 , -0.15155 , 0.78321 , -0.91241 , -1.6106 , -0.64426 , -0.51042 ] `

它是一个由 50 个数字组成的列表。光看这些数值，我们看不出太多名堂。但让我们把它稍微可视化一下，以便能把它和其他词向量进行比较。让我们把这些数字排成一行：

![king 嵌入排成一行](https://static.cyub.vip/images/202612/king-white-embedding.png)

让我们根据数值给这些格子着色（接近 2 时为红色，接近 0 时为白色，接近 -2 时为蓝色）：

![按数值着色](https://static.cyub.vip/images/202612/king-colored-embedding.png)

接下来我们忽略数字，只看颜色来表示格子的数值。现在把 “king” 和其他词对比一下：

![king 与其他词对比](https://static.cyub.vip/images/202612/king-man-woman-embedding.png)

看到 “Man”（男人）和 “Woman”（女人）彼此之间，比它们各自与 “king” 之间要相似得多吗？这说明了点什么。这些向量表示捕捉到了这些词相当多的信息/含义/关联。

再来看另一组例子（通过纵向扫描各列、寻找颜色相近的列来比较）：

![更多词嵌入对比](https://static.cyub.vip/images/202612/queen-woman-girl-embeddings.png)

有几点值得指出：

1. 所有这些不同的词中都贯穿着一根笔直的红色列。它们在这个维度上很相似（而我们并不知道每个维度分别编码了什么）。
2. 你可以看到 “woman” 和 “girl” 在很多地方彼此相似。“man” 和 “boy” 也是如此。
3. “boy” 和 “girl” 也有彼此相似、但与 “woman” 或 “man” 不同的地方。这些会不会是在编码某种模糊的“年轻”概念？有可能。
4. 除了最后一个词，其他词都是表示人的词。我加了一个物体（water，水）来展示类别之间的差异。比如，你可以看到那根蓝色列一路向下，到 “water” 的嵌入之前就中断了。
5. “king” 和 “queen” 有一些明显彼此相似、且与其他所有词都不同的位置。这些会不会是在编码某种模糊的“王权”概念？

## 类比

> “词语可以承载我们想要的一切重负。所需的只是共识，以及一个可以建基于其上的传统。” ——《沙丘神帝》

展示嵌入惊人性质的著名例子，就是类比（analogies）的概念。我们可以对词嵌入做加法和减法，并得出有趣的结果。最著名的例子是这个公式：“king” - “man” + “woman”：

![king - man + woman](https://static.cyub.vip/images/202612/king-man+woman-gensim.png)

*使用 Python 的 [Gensim](https://radimrehurek.com/gensim/) 库，我们可以对词向量做加减，它会找出与结果向量最相似的词。图中显示了一个最相似词的列表，每个词都带有它的余弦相似度。*

我们可以像之前那样把这个类比可视化：

![类比可视化](https://static.cyub.vip/images/202612/king-analogy-viz.png)

*“king-man+woman” 得到的结果向量并不完全等于 “queen”，但 “queen” 是这个集合里 40 万个词嵌入中与它最接近的词。*

现在我们已经看过了训练好的词嵌入，接下来多了解一些训练过程。但在进入 word2vec 之前，我们需要先看看词嵌入的一个概念上的“前辈”：神经语言模型。

# 语言建模

> “先知不会被过去、现在与未来的幻象所迷惑。**语言的固定性决定了这种线性的区分。**先知握有打开语言之锁的钥匙。
>
> 这不是一个机械的宇宙。事件的线性推进是由观察者强加的。因果？根本不是那么回事。**先知说出命中注定的言语。**你瞥见了一件‘注定要发生’的事。但先知的瞬间释放出某种具有无限预兆与力量的东西。宇宙经历了一场幽灵般的位移。” ——《沙丘神帝》

如果要举一个 NLP 应用的例子，最好的例子之一就是智能手机键盘的“下一个词预测”功能。这是数十亿人每天使用数百次的功能。

![智能手机键盘](https://static.cyub.vip/images/202612/swiftkey-keyboard.png)

下一个词预测是一个可以由*语言模型（language model）*来解决的任务。语言模型接收一个词列表（比如两个词），并尝试预测跟在它们后面的词。

在上面的截图中，我们可以把模型想象成：接收了这两个绿色词（`thou shalt`），并返回了一个建议列表（其中 “not” 是概率最高的那个）：

![thou shalt not](https://static.cyub.vip/images/202612/thou-shalt-_.png)

我们可以把模型想象成下面这个黑盒子：

![黑盒模型](https://static.cyub.vip/images/202612/language_model_blackbox.png)

但实际上，模型并不只输出一个词。它实际上会为它所知道的所有词（模型的“词汇表”，可以从几千到一百多万个词不等）输出一个概率分数。然后键盘应用需要找出分数最高的词，并把它们呈现给用户。

![输出概率向量](https://static.cyub.vip/images/202612/language_model_blackbox_output_vector.png)

*神经语言模型的输出，是模型所知道的所有词的概率分数。我们在这里把概率说成百分比，但实际上 40% 在输出向量中会表示为 0.4。*

经过训练后，早期的神经语言模型（[Bengio 2003](http://www.jmlr.org/papers/volume3/bengio03a/bengio03a.pdf)）会分三步来计算一个预测：

![三步预测](https://static.cyub.vip/images/202612/neural-language-model-prediction.png)

在我们讨论嵌入时，第一步与我们的关系最大。训练过程的成果之一，就是这个矩阵：它包含我们词汇表中每个词的一个嵌入。在预测时，我们只需查一下输入词的嵌入，然后用它们来计算预测：

![查嵌入矩阵](https://static.cyub.vip/images/202612/neural-language-model-embedding.png)

现在让我们转向训练过程，进一步了解这个嵌入矩阵是如何得到的。

# 语言模型训练

> “一个过程，是无法通过把它停下来去理解的。理解必须随着过程的流动而移动，必须加入它、随它一起流动。” ——《沙丘》

语言模型相对大多数其他机器学习模型有一个巨大优势。这个优势就是，我们能够用现成的文本（running text）来训练它们——而这样的文本我们有的是。想想我们手边所有的书籍、文章、维基百科内容以及其他形式的文本数据。与之形成对比的是许多其他机器学习模型，它们需要手工打造的特征和专门收集的数据。

> “观其伴，知其词。”（You shall know a word by the company it keeps）—— J.R. Firth

词之所以能获得它们的嵌入，靠的是我们观察它们倾向于出现在哪些其他词的旁边。其机制是：

1. 我们拿到大量文本数据（比如，所有的维基百科文章）。
2. 我们有一个窗口（比如说三个词大小），让它在所有这些文本上滑动。
3. 这个滑动窗口为我们的模型生成训练样本。

![滑动窗口](https://static.cyub.vip/images/202612/wikipedia-sliding-window.png)

当这个窗口在文本上滑动时，我们（虚拟地）生成了一个用于训练模型的数据集。为了准确看清楚这是怎么做的，让我们看看滑动窗口如何处理这句话：

> “Thou shalt not make a machine in the likeness of a human mind”（尔等不可造出类人头脑的机器） ——《沙丘》

开始时，窗口位于句子的前三个词上：

![窗口在前三个词上](https://static.cyub.vip/images/202612/lm-sliding-window.png)

我们把前两个词作为特征，第三个词作为标签：

![特征与标签](https://static.cyub.vip/images/202612/lm-sliding-window-2.png)

*我们现在生成了数据集中的第一个样本，之后可以用它来训练语言模型。*

然后我们把窗口滑到下一个位置，创建第二个样本：

![第二个样本](https://static.cyub.vip/images/202612/lm-sliding-window-3.png)

*第二个示例现在也生成了。*

很快，我们就有了一个更大的数据集，记录着哪些词倾向于出现在不同词对之后：

![更大的数据集](https://static.cyub.vip/images/202612/lm-sliding-window-4.png)

在实践中，模型往往是在我们滑动窗口的同时训练的。但我发现，把“数据集生成”阶段与训练阶段在逻辑上分开会更清晰。除了基于神经网络的语言建模方法之外，一种叫 N-gram 的技术也曾被广泛用于训练语言模型（参见：[Speech and Language Processing](http://web.stanford.edu/~jurafsky/slp3/) 第 3 章）。想看这种从 N-gram 到神经模型的转变如何反映在真实产品中，[这里是 Swiftkey 2015 年的一篇博客](https://blog.swiftkey.com/neural-networks-a-meaningful-leap-for-mobile-typing/)。Swiftkey 是我最爱的安卓键盘，这篇文章介绍了他们的神经语言模型，并与他们之前的 N-gram 模型做了对比。我喜欢这个例子，因为它展示了嵌入的算法特性是如何被用营销话术来描述的。

## 瞻前顾后

> “悖论是一个指针，告诉你要看到它之外的东西。如果悖论让你烦恼，那正暴露了你对绝对的深深渴望。相对主义者只是把悖论当作有趣、或许令人发笑，甚至——可怕的想法——具有教育意义的东西。” ——《沙丘神帝》

根据你在前文中了解到的知识，来填空：

![填空](https://static.cyub.vip/images/202612/jay_was_hit_by_a_.png)

我在这里给你的上下文，是空词之前的五个词（以及前面提到过的 “bus”）。我敢肯定大多数人会猜 `bus` 这个词应该填进空里。但如果我再多给你一条信息——空词之后的一个词，这会不会改变你的答案？

![填 bus](https://static.cyub.vip/images/202612/jay_was_hit_by_a_bus.png)

这完全改变了应该填进空里的词。现在 `red` 成了最可能填进空里的词。我们从中了解到的是：一个特定词前后的词都承载着信息价值。事实证明，同时考虑两个方向（我们要猜的那个词左边和右边的词）会得到更好的词嵌入。让我们看看如何调整训练模型的方式来兼顾这一点。

# Skip-gram

> “智慧是在错误的领域里，用有限的数据去碰运气——在那个领域里，犯错不仅可能，而且必要。” ——《沙丘异端》

不再只看目标词之前的两个词，我们也可以看它之后的两个词。

![前后都看](https://static.cyub.vip/images/202612/continuous-bag-of-words-example.png)

如果我们这样做，我们正在虚拟构建、并用来训练模型的数据集就会是这样：

![CBOW 数据集](https://static.cyub.vip/images/202612/continuous-bag-of-words-dataset.png)

这被称为**连续词袋（Continuous Bag of Words，CBOW）**架构，在[其中一篇 word2vec 论文](https://arxiv.org/pdf/1301.3781.pdf)  中有描述。另一种也往往表现出色结果的架构，做法略有不同。

这种架构不是根据上下文（它前后的词）来猜一个词，而是反过来：用当前词去猜测相邻的词。我们可以把它在训练文本上滑动的窗口想象成这样：

![Skip-gram 窗口](https://static.cyub.vip/images/202612/skipgram-sliding-window.png)

*绿色格子里的词是输入词，每个粉色框都是一个可能的输出。*

这些粉色框之所以深浅不同，是因为这个滑动窗口实际上在训练数据集中创建了四个独立的样本：

![四个样本](https://static.cyub.vip/images/202612/skipgram-sliding-window-samples.png)

这种方法被称为 **Skip-gram** 架构。我们可以把滑动窗口想象成在做以下事情：

![滑动窗口动作](https://static.cyub.vip/images/202612/skipgram-sliding-window-1.png)

这会给训练数据集添加这四个样本：

![四个样本加入](https://static.cyub.vip/images/202612/skipgram-sliding-window-2.png)

然后我们把窗口滑到下一个位置：

![滑到下一个位置](https://static.cyub.vip/images/202612/skipgram-sliding-window-3.png)

这会生成我们接下来的四个样本：

![接下来的四个样本](https://static.cyub.vip/images/202612/skipgram-sliding-window-4.png)

再过几个位置，我们就有多得多的样本了：

![大量样本](https://static.cyub.vip/images/202612/skipgram-sliding-window-5.png)

## 回顾训练过程

> “穆阿迪布学得很快，因为他最初接受的训练就是关于如何学习。而所有课程中的第一课，就是他能够学习这一基本信念。令人震惊的是，有多少人不相信自己能够学习，还有更多的人认为学习是件难事。” ——《沙丘》

现在我们已经有了从现成文本中提取出来的 Skip-gram 训练数据集，让我们瞥一眼如何用它来训练一个预测相邻词的基础神经语言模型。

![Skip-gram 训练数据集](https://static.cyub.vip/images/202612/skipgram-language-model-training.png)

我们从数据集中的第一个样本开始。我们取出特征，喂给未训练的模型，让它预测一个合适的相邻词。

![喂给模型](https://static.cyub.vip/images/202612/skipgram-language-model-training-2.png)

模型执行那三步，输出一个预测向量（为其词汇表中的每个词分配一个概率）。由于模型尚未训练，它的预测在这个阶段肯定是错的。但这没关系。我们知道它本该猜出哪个词——就是我们当前用来训练模型的那一行中的标签/输出格子：

![目标向量](https://static.cyub.vip/images/202612/skipgram-language-model-training-3.png)

*“目标向量”指的是：目标词的概率为 1，其他所有词的概率为 0。*

模型差了多少？我们把两个向量相减，得到一个误差向量：

![误差向量](https://static.cyub.vip/images/202612/skipgram-language-model-training-4.png)

现在可以用这个误差向量来更新模型，这样下次当它收到 `not` 作为输入时，就更有可能猜出 `thou`。

![更新模型](https://static.cyub.vip/images/202612/skipgram-language-model-training-5.png)

训练的第一步到此结束。我们从这一步中得到了对涉及的词（`not`、`thou`、`aaron` 和 `taco`）稍微更好的嵌入。现在我们继续处理数据集中的下一个样本，然后是下一个，直到覆盖数据集中的所有样本。这就完成了训练的一个*轮次（epoch）*。我们这样重复若干轮次，然后就有了训练好的模型，可以从中提取嵌入矩阵，用于任何其他应用。

虽然这扩展了我们对过程的理解，但这仍然不是 word2vec 实际的训练方式。我们还缺几个关键想法。

# 负采样

> “想要理解穆阿迪布，却不理解他的死敌哈克南人，就好比想要认识真理却不认识谬误。那是试图看到光明却不认识黑暗。这不可能。” ——《沙丘》

回想一下这个神经语言模型计算预测的三个步骤：

![三步](https://static.cyub.vip/images/202612/language-model-expensive.png)

第三步从计算的角度来看非常昂贵——尤其是考虑到我们会对数据集中的每个训练样本都做一次（轻易就是数千万次）。我们需要做点什么来提升性能。

一种方法是把我们的目标拆成两步：

1. 生成高质量的词嵌入（不用操心下一个词预测）。
2. 用这些高质量嵌入来训练一个语言模型（来做下一个词预测）。

我们在这篇文章里聚焦于第 1 步，因为我们的重点是嵌入。为了用一个高性能的模型生成高质量嵌入，我们可以把模型的任务从“预测相邻词”：

![预测相邻词](https://static.cyub.vip/images/202612/predict-neighboring-word.png)

切换成这样一个模型：它接收输入词和输出词，并输出一个分数，指示它们是否是相邻词（0 表示“不是相邻词”，1 表示“是相邻词”）。

![是否相邻](https://static.cyub.vip/images/202612/are-the-words-neighbors.png)

这个简单的切换，把我们需要的模型从神经网络变成了逻辑回归模型——因此计算起来变得简单得多、快得多。

这个切换要求我们改变数据集的结构——标签现在是一个新列，取值为 0 或 1。它们将全都是 1，因为我们添加的所有词都是相邻词。

![0/1 标签数据集](https://static.cyub.vip/images/202612/word2vec-training-dataset.png)

现在这可以以极快的速度计算——几分钟内处理数百万个样本。但有一个漏洞需要我们堵上。如果我们所有的样本都是正样本（目标为 1），我们就给了一个“投机取巧”的模型以可乘之机：它总是返回 1，从而获得 100% 的准确率，却什么都没学到，生成一堆垃圾嵌入。

![投机取巧的模型](https://static.cyub.vip/images/202612/word2vec-smartass-model.png)

为了解决这个问题，我们需要往数据集里引入*负样本（negative samples）*——即不是相邻词的词的样本。对于这些样本，我们的模型需要返回 0。这样一来，模型就必须下功夫去解决这个挑战——但仍以极快的速度。

![负样本](https://static.cyub.vip/images/202612/word2vec-negative-sampling.png)

*对于我们数据集中的每个样本，我们都会添加**负样本**。它们有相同的输入词，标签为 0。*

但我们用什么词来填充输出词呢？我们从词汇表中随机采样一些词。

![随机采样词](https://static.cyub.vip/images/202612/word2vec-negative-sampling-2.png)

这个想法受到[噪声对比估计（Noise-contrastive estimation）](http://proceedings.mlr.press/v9/gutmann10a/gutmann10a.pdf)  的启发。我们把真实的信号（相邻词的正样本）与噪声（随机选择的、不是相邻词的词）进行对比。这在计算效率和统计效率之间取得了很好的权衡。

# 带负采样的 Skip-gram（SGNS）

我们现在已经涵盖了 word2vec 的两个核心思想：它们合在一起，就被称为“带负采样的 Skip-gram”（Skip-gram with Negative Sampling）。

![SGNS](https://static.cyub.vip/images/202612/skipgram-with-negative-sampling.png)

# Word2vec 训练过程

> “机器无法预见对人类重要的每一个问题。这是串行比特与连续整体之间的区别。我们拥有后者；机器被局限于前者。” ——《沙丘神帝》

既然我们已经确立了 Skip-gram 和负采样这两个核心思想，就可以更仔细地看看 word2vec 的实际训练过程了。

在训练过程开始之前，我们先对用来训练模型的文本做预处理。在这一步，我们确定词汇表的大小（我们称之为 `vocab_size`，可以把它想象成比如说 10,000），以及哪些词属于这个词汇表。

在训练阶段开始时，我们创建两个矩阵——一个 `Embedding`（嵌入）矩阵和一个 `Context`（上下文）矩阵。这两个矩阵为词汇表中的每个词都存有一个嵌入（所以 `vocab_size` 是它们的维度之一）。第二个维度是我们希望每个嵌入有多长（`embedding_size`——300 是个常见的值，但我们在本文前面看过的例子是 50）。

![两个矩阵](https://static.cyub.vip/images/202612/word2vec-embedding-context-matrix.png)

在训练过程开始时，我们用随机值初始化这两个矩阵。然后开始训练过程。在每一步训练中，我们取一个正样本及其关联的负样本。让我们取第一组：

![第一组样本](https://static.cyub.vip/images/202612/word2vec-training-example.png)

现在我们有了四个词：输入词 `not` 和输出/上下文词：`thou`（真正的相邻词）、`aaron` 和 `taco`（负样本）。接着我们查它们的嵌入——对于输入词，我们在 `Embedding` 矩阵里查。对于上下文词，我们在 `Context` 矩阵里查（尽管两个矩阵都为词汇表中的每个词存有嵌入）。

![查嵌入](https://static.cyub.vip/images/202612/word2vec-lookup-embeddings.png)

然后，我们把输入嵌入与每个上下文嵌入做点积。在每种情况下都会得到一个数字，这个数字表示输入嵌入和上下文嵌入的相似度。

![点积](https://static.cyub.vip/images/202612/word2vec-training-dot-product.png)

现在我们需要一种方法把这些分数转化成看起来像概率的东西——我们需要它们全都是正数，且取值在 0 到 1 之间。这正是 [sigmoid](https://jalammar.github.io/feedforward-neural-networks-visual-interactive/#sigmoid-visualization)（[逻辑函数](https://en.wikipedia.org/wiki/Logistic_function)）的拿手好戏。

![sigmoid](https://static.cyub.vip/images/202612/word2vec-training-dot-product-sigmoid.png)

现在我们可以把 sigmoid 运算的输出当作模型对这些样本的输出。你可以看到，无论是在 sigmoid 运算之前还是之后，`taco` 的分数都是最高的，`aaron` 的分数仍然是最低的。

既然未训练的模型已经做出了预测，而我们又有真实的标签可以用来对照，那么让我们计算模型的预测中有多少误差。做法就是：用目标标签减去 sigmoid 分数。

![误差](https://static.cyub.vip/images/202612/word2vec-training-error.png)

*`error`（误差）= `target`（目标）- `sigmoid_scores`*

接下来就是“机器学习”中“学习”的部分了。我们现在可以用这个误差分数来调整 `not`、`thou`、`aaron` 和 `taco` 的嵌入，这样下次再做这个计算时，结果会更接近目标分数。

![更新嵌入](https://static.cyub.vip/images/202612/word2vec-training-update.png)

这一步训练到此结束。我们从中得到了这一步涉及的词（`not`、`thou`、`aaron` 和 `taco`）稍微更好的嵌入。现在我们进入下一步（下一个正样本及其关联的负样本），再重复同样的过程。

![下一步](https://static.cyub.vip/images/202612/word2vec-training-example-2.png)

随着我们在整个数据集上循环多次，嵌入不断得到改进。然后我们就可以停止训练过程，丢弃 `Context` 矩阵，把 `Embeddings` 矩阵用作下一个任务的预训练嵌入。

# 窗口大小与负样本数量

word2vec 训练过程中两个关键的超级参数（超参数）是窗口大小和负样本数量。

![窗口大小](https://static.cyub.vip/images/202612/word2vec-window-size.png)

不同的任务由不同的窗口大小来更好地服务。一个[经验法则](https://youtu.be/tAxrlAVw-Tk?t=648)是：较小的窗口大小（2-15）得到的嵌入中，两个嵌入之间较高的相似度分数表明这些词是*可互换的*（注意，如果我们只看它们的上下文词，反义词往往是可互换的——例如 *good* 和 *bad* 常常出现在相似的上下文中）。较大的窗口大小（15-50，甚至更大）得到的嵌入中，相似度更多地指示了词之间的*相关性*。在实践中，你往往需要提供[标注](https://youtu.be/ao52o9l6KGw?t=287)来引导嵌入过程，从而为你的任务带来有用的相似度含义。Gensim 的默认窗口大小是 5（输入词本身之外，还有输入词之前的五个词和之后的五个词）。

![负样本数量](https://static.cyub.vip/images/202612/word2vec-negative-samples.png)

负样本数量是训练过程中的另一个因素。原始论文规定 5-20 是一个不错的负样本数量。它还指出，当你的数据集足够大时，2-5 似乎就足够了。Gensim 的默认值是 5 个负样本。

# 结论

> “如果它超出了你的标尺，那么你所面对的是智能，而不是自动化。” ——《沙丘神帝》

我希望你现在对词嵌入和 word2vec 算法有了一定的认识。我也希望，今后当你读到一篇提到“带负采样的 Skip-gram”（SGNS）的论文时（比如本文开头提到的那些推荐系统论文），你对这些概念能有更好的把握。一如既往，欢迎所有反馈 [@JayAlammar](https://twitter.com/JayAlammar)。

# 参考资料与延伸阅读

- [Distributed Representations of Words and Phrases and their Compositionality](https://papers.nips.cc/paper/5021-distributed-representations-of-words-and-phrases-and-their-compositionality.pdf) 
- [Efficient Estimation of Word Representations in Vector Space](https://arxiv.org/pdf/1301.3781.pdf) 
- [A Neural Probabilistic Language Model](http://www.jmlr.org/papers/volume3/bengio03a/bengio03a.pdf) 
- Dan Jurafsky 与 James H. Martin 所著的 [Speech and Language Processing](https://web.stanford.edu/~jurafsky/slp3/) 是 NLP 领域的一本权威资源。Word2vec 在第 6 章中讨论。
- [Yoav Goldberg](https://twitter.com/yoavgo) 的 [Neural Network Methods in Natural Language Processing](https://www.amazon.com/Language-Processing-Synthesis-Lectures-Technologies/dp/1627052984) 是一本关于神经 NLP 主题的佳作。
- [Chris McCormick](http://mccormickml.com/) 写过一些关于 Word2vec 的精彩博客文章。他最近还发布了 [The Inner Workings of word2vec](https://www.preview.nearist.ai/paid-ebook-and-tutorial)，一本专注于 word2vec 内部机制的电子书。
- 想读代码？这里有两个选择：
    - Gensim 的 [word2vec Python 实现](https://github.com/RaRe-Technologies/gensim/blob/develop/gensim/models/word2vec.py)
    - Mikolov 的[原始 C 语言实现](https://github.com/tmikolov/word2vec/blob/master/word2vec.c)——更好的是 Chris McCormick 的[这个带详细注释的版本](https://github.com/chrisjmccormick/word2vec_commented/blob/master/word2vec.c)。
- [Evaluating distributional models of compositional semantics](http://sro.sussex.ac.uk/id/eprint/61062/1/Batchkarov,%20Miroslav%20Manov.pdf)
- [On word embeddings](http://ruder.io/word-embeddings-1/index.html)，[第 2 部分](http://ruder.io/word-embeddings-softmax/)
- [Dune（沙丘）](https://www.amazon.com/Dune-Frank-Herbert/dp/0441172717/)
