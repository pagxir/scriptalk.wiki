[参考](http://linux-wiki.cn/wiki/zh-hans/%E8%A1%A5%E4%B8%81(patch)%E7%9A%84%E5%88%B6%E4%BD%9C%E4%B8%8E%E5%BA%94%E7%94%A8)

发明原因：
```
但是回溯到80年代中期,通过网络不是很容易发放升级版.人们通常通过300-1200波特率的modem连接网络,
是不可能以轻松的态度把上兆的源代码来回传递,而现在这种情况很正常. 

所以Wall写了一个小程序,称为"patch".Patch带有一个压缩的新的升级源代码并可以应用于以前的源代码.
Patch能够提高旧代码更新的速度,并且甚至非常聪明地考虑以前的源代码作过的变化.

作为黑客,Wall是一个相当慎重的人,但那并不意味着他总是很谦让."patch改变了计算机文化",wall说. 
"我多年来一直相信patch是他一个对opensource文化最重要的贡献,尽管他从来没有象Perl或者Rn作到
的那样吸引这种更大,更诱人的工程的注意力."opensource运动的最著名的领导人之一Eric Raymond说. 

"Patch可能是迄今为止最成功的活儿",Raymond说道,"Larry有效地创造了,至少是关键性地促成了,
被Linux验证了的现代化的高度分布的开发模式." 
Patch之后是Perl.表面上,他是完全不同的东东,一个高度复杂的"脚本"语言,为那些需要写自动任务,
连接不兼容程序和系统或者解决难以应付的问题的程序员打算.
Perl起源于1986,那时Wall是Burroughs公司的附属公司的一个系统管理员.那时,他致力于加州
Santa Monica和Paoli,Pa.的计算机之间信息的同步交换有关的"NSA的一个秘密项目",
但NSA不止希望希望信息的同步--它还希望生成关于每次交换的报表,而Wall现有的工具
没有一样可以胜任这个任务.
把所有的事情结合起来需要一个应急解决方案,一个编程的活儿,最终成为Perl----
实用提取和报表语言(Practical Extraction and Report Language). 
```

例子
```
diff -Nur linux-2.4.15/Makefile linux/Makefile
--- linux-2.4.15/Makefile       Thu Nov 22 17:22:58 2001
+++ linux/Makefile      Sat Nov 24 16:21:53 2001
@@ -1,7 +1,7 @@
 VERSION = 2
 PATCHLEVEL = 4
-SUBLEVEL = 15
-EXTRAVERSION =-greased-turkey
+SUBLEVEL = 16
+EXTRAVERSION =
 KERNELRELEASE=$(VERSION).$(PATCHLEVEL).$(SUBLEVEL)$(EXTRAVERSION)
……
```