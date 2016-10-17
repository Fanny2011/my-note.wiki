Ethereum: a secure decentralized generalised transaction ledger homestead draft

**摘要：**除了Bitcoin外的若干项目，都证明了交易有加密保护的区块链模式的价值。每个这样的项目可以被看作是一个简单的，运行在去中心化、单一的电脑资源上的应用程序。我们可以称这种模式为共享状态的交易单机。
以太坊对这种模式进行了一般性的推广。此外，它提供了多个这样的资源，每一个都有不同的状态和运行代码，但能够通过一种消息传递框架与其他资源进行交互。我们讨论它的设计，实施问题，它提供的机遇和未来我们想得到的障碍。

**1.介绍**
随着无处不在的互联网连接，全球信息传播已变得令人难以置信的便宜。Bitcoin等技术层次已经证明，通过默认、共识机制和社会契约的自愿原则的力量，是可以使用互联网实现一个去中心化的价值传递系统的。这个系统在全世界各地共享，并且几乎免费的使用。该系统可以说是一个加密安全的，基于交易的状态机的特殊版本。随后的系统，比如Namecoin，改写了这种原初的“货币应用”的技术，尽管它很简单。
以太坊是一个尝试建立广义技术的项目；该技术可以使得所有基于交易的状态机概念都能建立起来。此外，它的目的是提供给末端开发者一个紧密集成的端到端系统以构建软件，这是一种在主流上迄今为止还未被开发出来的计算模式：可信赖的对象消息计算框架。

**1.1	驱动因素。**这个项目有许多目标；一个关键的目标是促进没有另外的办法相互信任的个体之间的交易。这可能是由于地域分隔、接口障碍或者可能是不兼容、无权限、不情愿、费用、不确定性、不方便或现有法律制度的腐败造成的。为了指定一个状态改变系统，通过丰富和明确的语言以及更进一步地架构一个我们有理由相信协议将被自动执行的系统，我们将最终实现上述目标。
在这个建议的系统中的交易有几个在现实世界中不常出现的属性。往往很难自然地从公正算法解释中得到判定的廉洁性。透明度，或从交易日志和规则或指导代码中准确地看到一个状态或看清判定是如何发生的能力，这些从来没有在人造系统中完美地发生过，因为自然语言一定是模糊的，信息常常缺失，而陈旧的偏见是难以动摇的。
综上，我希望提供一个系统，使得用户可以得到保证，无论与他们交互的是哪个个体、系统或组织，他们可以绝对的信心在可能的结果以及这些结果可能如何出现的情况下这样去做。

**1.2. 之前的工作。**Buterin [2013a]首先提出这一工作的核心是在2013年11月。虽然目前在许多方面得到了发展，但具有图灵完备的语言和高效无限交易间存储能力的区块链关键功能仍然保持不变。
Hashcash，由Back [2002](在五年回顾展中)引入，首次提供了以加密证明作为计算支出的方式以在互联网上传递有价值信号的思路。尽管没有被广泛采用，该工作后来被Nakamoto [2008]使用和扩展，用来设计一个加密安全机制，该机制在一系列加密签名金融交易的顺序和内容上分散社会共识。这个项目的成果，Bitcoin，让我们得以首次一窥分散交易分类账中的奥秘。
其它建立在Bitcoin成功基础上的项目；alt-coins通过改动协议引入了许多的其它货币。最著名的，比如Sprankel [2013]讨论过的Litecoin和Primecoin。其它项目寻求该协议的核心价值内容机制并重新利用它；Aron [2012]讨论过，例如Namecoin项目致力于提供一个分散的域名解析系统。
其它项目仍致力于建立在Bitcoin网络本身上，利用放置在系统中的大量价值和进入共识机制的大量算力。Mastercoin项目，由Willett [2013]首次提出，旨在建立一个更丰富的协议，它通过利用核心协议的一些辅助部分涉及了许多额外的建立在Bitcoin协议之上的高级特性。Coloured Coins项目，由Rosenfeld [2012]提出，采取了类似的但更简化的策略，它美化了交易规则，以便打破Bitcoin基础货币的可替代性和允许通过特殊的“chroma-wallet” 软件协议感知片段创建和跟踪token。

**2. 区块链范式**
以太坊可看作是一个基于交易的状态机，交易联结了两个状态。
交易被封装成块，块与块之间通过加密的hash值作为某种形式的引用而连接在一起形成链。块函数作为一个日志，记录了一系列的交易以及以前的块和表示最终状态的标识符（虽然最终状态本身不被存储，因为它太大了）。
Section 11.5讨论了proof-of-work
 
在Ω是块最终确定状态转移函数（奖励指定方的函数）；B是这一块，其中包括一系列涉及到其他一些部件的交易；而Π是块级的状态转移函数。
2.1. Value
2.2. Which History? 分叉问题。我们用以产生共识的方案是一个简化版本的GHOST协议，由Sompolinsky [ 2013 ]引入。这个过程在section10中详细描述。

3. 约定
state values σ；machine-state μ
Υ, the Ethereum state transition function.
C, the general cost function
KEC；KEC512
T，an Ethereum transaction
标量和固定大小的字节序列（即数组）都表示为正常小写字母，例如，n在文档中用于表示交易随机数。具有特殊含义的可能被表示为希腊字母，例如，δ给定操作堆栈所需的项数。
o用来表示信息调用的输出数据的字节序列。
 正整数集合； 字节序列集合，section4.3有详细介绍。
f^*表示 f的相似标本，section4.3有详细介绍。
l表示序列中的最后一项。

4. 块，状态和交易
4.1. World State。
state = mapping ( address -> account state )
This mapping in a trie, and stored in the state database, not stored on the blockchain.
每个state都有一个root hash，所有的root hashes都存在blockchain里。
account state = nonce + balance + storageRoot + codeHash
nonce：从该地址发送的交易数；由该账户创建的合同数
balance：该地址拥有的Wei数
storageRoot：含有该account的trie的root hash  ？
codeHash：该账户的EVM code的hash，（当该地址收到一个消息调用时执行该段代码），该段代码一旦创建不可更改
world-state collapse function 
    KEC?

4.2. The Transaction. 
两种类型的交易，contract creation transaction和message call transaction
它们的共同域有：
	nonce：发送者发送的交易数
	gasPrice：每单位gas需支付的Wei数
	gasLimit：执行该交易的最大gas数
	to：message call的接受者地址／contract creation的话是∅
	value：传递给message call接受者的Wei数／contract creation新建账户的基金
	v, r, s：交易的签名？
不同之处在于，
contract creation有：
	init：


4.1 World State。
The world state = mapping(address -> account states) //address: 160bit identifiers, account states as RLP
The world state is not stored on blockchain, but in trie (Appendix D).












Node 都是以rlp格式存着的，除了root_node(总会存它的hash值)，如果node的rlp格式长度超过32，就会以[hash值-node的rlp格式]存在数据库里。
