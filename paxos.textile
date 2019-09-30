Paxos Made Simple

# 基本概念
***

Proposal Value：     提议的值
Proposal Number：    提议编号，要求提议编号不能冲突（唯一）
Proposal：           提议 = 提议的值 + 提议编号
Proposer：           提议发起者
    Proposer有两个行为：1.向acceptor发prepare请求；2.向acceptor发accept请求
Acceptor：           提议接受者
    根据协议规则，对proposer的请求进行应答
Learner：            提议学习者
    根据acceptor的状态，得到最终被确定的值

# 假定
{n,v}：提议编号为n提议的值为v的提议
(m, {n,v})为承诺了(promise)prepare(m)请求，并接受了提议{n,v}

# 协议过程
第一阶段A
Proposer选择一个提议编号n，向所有的Acceptor广播Prepare（n）请求
第一阶段B
Acceptor接收到Prepare（n）请求，
（1）若提议编号n比之前接受的Prepare请求都要大（包含首次收到提议），则承诺将不会接受提议编号比n小的提议，并且带上之前（若有）Accepted的提议中编号小于n的最大的提议；
（2）否则不予理会
第二阶段A
proposer得到了多数Acceptor的承诺后（若没有不再继续，而是重头开始）
（1）如果没有发现有一个Acceptor接受（accepted）过一个值（promised中没有携带提议信息），那么向所有的Acceptor发起自己的值和提议编号n；
（2）否则，从所有接受过的值中选择对应的提议编号最大的，作为自己提议的值（代替原有的），同时提议编号仍然为n（自己的那个）
第二阶段B
Acceptor接收到提议后，如果该提议编号不违反自己做过的承诺（见第一阶段B），则接受(accepted)该提议

***
