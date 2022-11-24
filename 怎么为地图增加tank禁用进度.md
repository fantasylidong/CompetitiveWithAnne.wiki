# 前言
因为不想玩家每次就打那一个位置的克，多一点变化，所以前5局禁用tank位置投票。
由此产生一点问题，某些地图的某个位置tank根本没法打，所以我们就需要把这个位置禁用，来增加自己5次坐牢前的通过率。
但是我目前不是很有时间维护这个tank禁止进度，所以教社区玩家怎么pull request到我项目里禁用掉一些进度的克。

# 初始步骤
1. 想要pull request到我Github项目内，首先需要注册GitHub。
> Github注册网址： https://github.com/join
2. 注册完成后进入本项目： https://github.com/fantasylidong/CompetitiveWithAnne/
3. 接着，点一下右上角的fork，fork本项目进行修改
<img width="308" alt="image" src="https://user-images.githubusercontent.com/22582796/203806723-c5fc042e-adab-4d2a-a58d-83592c647e99.png">

4. 下载Github Desktop，下载地址：https://desktop.github.com/
5. 下载之后登录你刚刚注册得Github项目，然后下载你fork的项目：
选择clone Repository

<img width="682" alt="image" src="https://user-images.githubusercontent.com/22582796/203807798-0c008a2b-0445-43a6-a7dd-dd117b883eec.png">

选择你刚刚fork的Repository

<img width="253" alt="image" src="https://user-images.githubusercontent.com/22582796/203807930-e8b80dab-c86e-4b4e-b6f0-3b197a577e8a.png">


**到这一步，初始步骤就完成了**

# 修改想要禁用的tank位置
因为AnneHappy有5个模式，所以需要修改5个对应对应位置，但是只需要更改2个，其他的都一样，做好复制就行。
主要修改位置是：
1. cfg/cfgogl/annehappy/mapinfo.txt cfg/cfgogl/witchparty/mapinfo.txt cfg/cfgogl/allcharger/mapinfo.txt
2. cfg/cfgogl/hunter/mapinfo.txt cfg/cfgogl/alone/mapinfo.txt

就是因为单人模式和多人模式机关小僵尸数量不同，导致有2个需要修改

接着以annehappy模式的mapinfo为例

	"c1m1_hotel"
	{
		"start_point"		"427.606232 5739.467773 2926.982178"
		"end_point"			"2045.685913 4429.264160 1246.031250"
		"start_dist"		"100.000000"
		"start_extra_dist"	"0.000000"
		"end_dist"			"200.000000"
		"tank_z_fix"		"1"
		"max_tank_z"		"1200.000000"
		"tank_warpto"		"2168.357666 5803.427734 2464.031250"
		"max_distance"		"400"
		"tank_ban_flow"
		{
			"Before elevator exit"
			{
				"min"		"38"
				"max"		"79"
			}
			"Early spawns"
			{
				"min"		"0"
				"max"		"24"
			}
		}
	}

我们需要修改的就是tank ban flow这一项
如果我们需要在原来基础上新增一段ban进度，类似于以下处理

	"c1m1_hotel"
	{
		"start_point"		"427.606232 5739.467773 2926.982178"
		"end_point"			"2045.685913 4429.264160 1246.031250"
		"start_dist"		"100.000000"
		"start_extra_dist"	"0.000000"
		"end_dist"			"200.000000"
		"tank_z_fix"		"1"
		"max_tank_z"		"1200.000000"
		"tank_warpto"		"2168.357666 5803.427734 2464.031250"
		"max_distance"		"400"
		"tank_ban_flow"
		{
			"Before elevator exit"
			{
				"min"		"38"
				"max"		"79"
			}
                        "名字，需要英文"
			{
				"min"		"27"
				"max"		"30"
			}
			"Early spawns"
			{
				"min"		"0"
				"max"		"24"
			}
		}
	}

注意，新加的段不能和上面其他进度重合,如果新加的区域可以和原来的合并，你就修改相对应得min或者max

然后把这份复制到witchparty模式和allcharger模式

然后同样修改hunter模式的mapinfo，然后复制一份到alone模式就完成了需要的修改。

# pull request
> 你修改完了还没有完，你还要把你修改的项目内容提交给我，我批准通过后才会第二天自动更新到电信Anne服务器上

这时候你需要点击你fork项目这里的contribute.
点击Open Pull Request, 如图

<img width="660" alt="image" src="https://user-images.githubusercontent.com/22582796/203804220-6920c9a2-add5-44dd-8139-874b83c94284.png">

接着你会来到这个界面，你要确定 
**Base Repository**  是 fantasylidong/CompetitiveWithAnne
**Head Repository** 是 你名字/CompetitiveWithAnne
如图

<img width="821" alt="image" src="https://user-images.githubusercontent.com/22582796/203804958-2bb9ca6f-b9b4-4aa6-8835-8aeea79ba905.png">


写好禁用的地图，和理由
然后提交，我通过之后第二天所有电信Anne服这个进度tank都将会被禁止。

