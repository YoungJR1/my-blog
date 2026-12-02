---
title: 【LGR-323-Div.4】洛谷入门赛 #54
published: 2026-11-29
description: 赛中通过了A、B、C、D，E题WA了一个点
tags:
  - 洛谷
  - Div4
  - 比赛复盘
category: 算法竞赛
draft: false
---
这场 [【LGR-323-Div.4】洛谷入门赛 #54](https://www.luogu.com.cn/contest/373991)) 一共 120 分钟，我在赛中通过了 A、B、C、D，E题WA了一个点。

## 做题记录

| 题目  |  思考、编码与调试用时 | 赛中结果 | 主要卡点              |
| --- | ----------: | ---- | ----------------- |
| A   |      约 4 分钟 | AC   | 无明显卡点             |
| B   |      约 5 分钟 | AC   | 无明显卡点             |
| C   |       约17分钟 | AC   | 有一个条件写错了后面调试对了    |
| D   |       约40分钟 | AC   | 先是想复杂了，后面换了个写法就好了 |
| E   | D题完成后到比赛结束前 | WA   | 对质数的处理存在问题        |


补题清单：E、F。

## E题：质因数分解存候选，判断条件要写好

这题要求我们找到满足题目条件的最大质数。由于每袋种子只能取出0或1颗种子，因此合法质数p必须满足：

`x mod p ==0`或`x mod p ==1`

求质因数可以这样写：
```
```cpp
vector<int> prime;
for(int i=2;i*i<=x;i++)
{
	if(x%i==0)
	{
		prime.push_back(i);
		while(x%i==0)
			x/=i;
	}
}
if(x>1)
	prine.push_back(i);
```
单次质因数分解时间复杂度为O(x^(1/2))。

## F题：双向链表模拟

这题我看要求对于数组元素进行修改，我就联想到了双向链表，奈何当场还是不太会这个模板（

对于题目中候选人的选择我们使用自己编写的select来判断当前学生所选的搭档。
```cpp
int select(int i)
{
	if(L[i]==0&&R[i]==n+1)
		return 0;
	if(L[i]==0)
		return R[i];
	if(R[i]==n+1)
		return L[i];
	return abs(a[i]-a[L[i]])<=abs(a[i]-[R[i]])?L[i]:R[i];
}
```

我们使用动态数组candidate存下每个人对应的搭档下标。对于每个人，我们判断他们的搭档对应的搭档是否是他，是就存入removed数组，在下一回合重新计算他们邻居的搭档，将他们存入next数组，不能匹配就跳过。如果removed.empty()返回值为0，说明剩下的人都无法配对，退出循环。对于每队符合条件的搭档，我们将round对应的回合数存入他们的ans中。将next数组和candidate交换，下一回合重新进行计算。

核心计算：
```cpp
while(!candidate.empty())
{
	vector<int> next,removed;
	for(int i:candidate)
	{
		if(ans[i]!=0)continue;
		choose[i]=select(i);
	}
	for(int i:candidate)
	{
		if(ans[i]!=0)continue;
		
		int j=choose[i];
		
		if(j!=0&&ans[j]==0&&choose[j]==i)
		{
			ans[i]=ans[j]=round;
			removed.push_back(i);
			removed.push_back(j);
		}
	}
	if(removed.empty())break;
	for(int i:removed)
	{
		int l=L[i];
		int r=R[i];
		
		if(l!=0&&ans[l]==0)
			next.push_back(l);
		if(r!=n+1&&ans[r]==0)
			next.push_back(r);
		del(i);
	}
	candidate.swap(next);
	round++;
}
```

# 总结

参加这场比赛之前，我或多或少参加过了一些洛谷的Div4，复盘后发现题目难度在`入门`~`普及+`区间，所以这次的比赛我给自己的目标是AK来着，这次没能AK，下次加油！