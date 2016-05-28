# 简洁计划任务框架
## 安装

使用 npm:

    $ npm install sdb-schedule

To run the tests:

    $ node test.js

## 描述

本模块是一个简洁的计划任务框架模块（基于**[node-schedule]**）。 你只需要简单的配置，就可以获得功能强大的计划任务控制功能。此模块提供了下列功能：
 - 使用 Cron 格式 灵活的配置计划任务
 - 可以在执行中，动态控制计划任务的开/关/更新
 - 任务的配置脚本可以放在系统任意位置。

## 配置

  配置文件是一个json格式的文件，定义了每个计划任务，结构大致如下:

```javascript
{
	"schedules":{
		"enableRoom":{
			"cron":"*/5 * * * * *",
			"fun":"./sc/enableRoom.js",
			"switch":true
		},
		"disableRoom":{
			"cron":"*/5 * * * * *",
			"fun":"./sc/disableRoom.js",
			"switch":false
		}
	}
}
```

All job defined in **schedules** fields, each job define as json object,must have 3 fields:(cron,fun and switch).

* **cron** , define job cron string.
* **fun**  , is the node function module, called when the time of arrival
* **switch**, switch,told sdb-schedules on/off this job

The cron format consists of:
```
*    *    *    *    *    *
┬    ┬    ┬    ┬    ┬    ┬
│    │    │    │    │    |
│    │    │    │    │    └ day of week (0 - 7) (0 or 7 is Sun)
│    │    │    │    └───── month (1 - 12)
│    │    │    └────────── day of month (1 - 31)
│    │    └─────────────── hour (0 - 23)
│    └──────────────────── minute (0 - 59)
└───────────────────────── second (0 - 59, OPTIONAL)
```
#### Unsupported Cron Features

Currently, `W` (nearest weekday), `L` (last day of month/week), and `#` (nth weekday
of the month) are not supported. Most other features supported by popular cron
implementations should work just fine.

[cron-parser] is used to parse crontab instructions.

## API
I am schedule framework, have two part:Frame and JobPlugin.

 - **Frame**, admin the Job Plugin.
 - **Job Plugin**, Implement the schedule Job work.

 Work flow like this:

 1. `var sc = require("sdb-schedule"); `  Require module sdb-schedules.
 1. `var app = sc( './config.json');` Construct sc object and give her ths config file path.
 1. `app.run();` Call run() start work.
 1. `app.stop();`  Stop work.

### Frame
 * [run()](#idFunRun), 启动计划任务.
 * [stop()](#idFunStop), 停止计划任务.
 * [updateJob(name,scCfg)](#idFunUpdateJob), 添加/更新计划任务。
 * [runJob(name)](#idFunRunJob), 运行指定名称的计划任务。
 * [stopJob(name)](#idFunStopJob), 停止指定名称的计划任务。

####run####
运行所有的计划任务，如果计划任务开关 *switch* 是 `true`。  
没有参数。

####stop####
停止所有的计划任务。
没有参数。

####updateJob####
`updateJob(name,scCfg )`

 - **name**, Job's name, string.
 - **scCfg**, Job's cfg.
```javascript
    {
    	"corn":<* * * * * * *>,
        "fun":"",
        "switch":true|false
    }
```
 更新计划任务：
 - 如果 **cron** 或者 **fun** 有变化，并且 任务正在运行，将会重启任务。
 - 如果任务没有运行，只是更新配置。
 - 如果任务不存在，则添加一个新的计划任务，但是不会启动它，如果你需要启动它，你必须手动通过调用 runJob接口函数来进行。


####runJob####
`runJob(name)`

 - **name**, Job's name, string.

####<span id="idFunStopJob">stopJob</span>####
`stopJob(name)`

 - **name**, Job's name, string.

### Job Plugin
Job Plugin,is node module, export as function has three parames.
`module.exports = function(sc,job,isStop){}`

 - **sc**, instance of sdb-schedule, you can call function
 - **job**, this job info
 - **isStop**, true means this is stop callback,you can clear resource and so on.

The following is a complete example, example demonstrates the following features:

 - Dynamically change the task properties
 - Stop the task

```javascript
module.exports = function(sc,job,isStop){
	if( isStop === true ){
		stop( sc,job );
	}else{
		run( sc,job );
	}
};

var g_cnt = 0;
function run( sc,job)
{
    console.log( 'run ' + 20002222 );
	g_cnt++;
	console.log( job['name'] + "  " + g_cnt +" : " + job['cron'] );
	if( g_cnt > 10 ){
		sc.stopJob( job['name'] );  // example stop this job
	}
	if( g_cnt > 3 ){
		sc.updateJob( job['name'], {
			"cron":"*/2 * * * * *",
			"fun":"./sc/enableRoom.js",
			"switch":true
		});
	}
}

function stop(sc,job)
{
	console.log( 'stop ' + 20002222 );
}

```

## 版权和声明

Copyright 2016+ shudingbo

Licensed under the **[MIT License]**.

[node-schedule]: https://github.com/node-schedule/node-schedule
[cron-parser]: https://github.com/harrisiirak/cron-parser
