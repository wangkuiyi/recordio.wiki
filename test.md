【打卡第十三课】

这一课的讲师把重点都画好了。我结合PaddlePaddle项目，说说我对前两个重点的理解：

1. “顺风，即一股强大的、对你所在的业务领域有利的市场驱动力。”

1. 经验二：崇高目标（Purpose Matter）

PaddlePaddle的工作其实也是顺风的——因为深度学习一定会在cloud和edge上发展，所以必须有能力营造包括特定cloud和edge上的芯片生态，所以得自己做一个深度学习框架，而不是用TensorFlow或者PyTorch，来支持我们要用好的特定的芯片，尤其是百度自己的XPU。

具体的逻辑如下：

1. 云（服务器）AI加速硬件不会只有CUDA，AMD在推出ROC架构的GPU，Intel在收购了Nervana之后也将推出自己的GPU。此外，当我们用Intel MKLDNN库进行深度学习计算的时候，可以更充分地利用Intel Xeon处理器的性能。

1. 端（edge）AI加速芯片很多了，QualComm的8xx系列、华为海思的NPU、Intel Movidius等。

1. 深度学习的基本计算单元是 operators。如果要利用好一种特定的加速硬件，就需要为（大部分）operators提供基于这种硬件的实现，或者叫 operator kernels。

1. TensorFlow、PyTorch、PaddlePaddle 都提供两种硬件实现：CPU（通用）kernels和CUDA kernels。

1. 实际上TensorFlow还有基于Google TPU的kernels，但是不开源——一旦开源，就公开了TPU硬件设计的很多细节。NVIDIA为了封闭CUDA的细节，采用了一个很复杂的方法——CUDA Linux driver分成两部分：一部分开源以便于和Linux kernel一起编译；另一部分不开源，以.so的形式发布。

1. 类似的，如果我们支持Movidius和XPU等硬件，我们也不会想开源其对应的kernels。

1. 如果我们用TensorFlow，就得为TensorFlow的operators写Movidius/XPU kernels。写了之后又不能贡献给TensorFlow的official repo，否则不仅便宜了其他用户，而且暴露了XPU细节。

1. 如果我们自己维护一个TensorFlow的git clone，那么就意味着如果要跟上TensorFlow社区在offical repo里的进展，我们得有一个很大的团队（数百人）去读每个月来自数千Google和社区的工程师的贡献，读懂每一个贡献，把它们的前因后果串联起来，然后选择那些我们需要的贡献，cherrypick到我们自己的TensorFlow clone里。且不论这是一个不可能的任务，至少其法律风险是很大的。
