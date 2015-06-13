
###### 更新团队信息

> `/team/updateProfile`

> `POST`

> `{status:0,msg:'成功'}`


<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>电话号码</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>name</td>
        <td>团队名称</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>address</td>
        <td>团队地址</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>memberCount</td>
        <td>团队成员</td>
        <td>是</td>
        <td></td>
    </tr>    
    <tr>
        <td>contactInfo</td>
        <td>联系电话</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>contacts</td>
        <td>联系负责人</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>qq</td>
        <td>QQ</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>startTime</td>
        <td>成立时间</td>
        <td>是</td>
        <td>yyyy-MM-dd</td>
    </tr>   
    <tr>
        <td>description</td>
        <td>简介</td>
        <td>是</td>
        <td></td>
    </tr>                 
</table>

***


###### 获取团队信息

> `/team/getProfile`

> `avatar 为头像图片key值`

> `POST`

> `{status:0,data:{id:1,name:'Tear团队',score:200,level:'2',isCertify:'Y',avatar:'sfdlj.png',email:'youjiangongshe@qq.com',qq:'1234567',contactInfo:'1391398888',address:'江苏南京市万达广场F座',contacts:'刘经理',memberCount:6,startupTime:'2013-08-08',description:'Tear团队是由员工和管理组成的一个共同体。',pics:[{id:1,url:'sdkf.png',displayOrder:1},{xxx},{xxx}]}}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>电话号码</td>
        <td>是</td>
        <td></td>
    </tr>
</table>

***

###### 获取职位列表

> `/team/getJobList`

> `POST`

> `{status:0,data:[{id:1,title:'急招兼职律师',status:'cancel',jobType:{Id:1,name:'礼仪',color:'red'},regionId:1,regionName:'建邺区',endDate:'2015-04-01',readCount:80,salary:'20.5',salaryUnit:'元/时',jobTag:[{id:1,code:'student',name:'学生兼职',color:'blue'},{id:2,code:'society',name:'社会兼职',color:'yellow'}]},{xxx},{xxx}]}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>电话号码</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>pageSize</td>
        <td>分页</td>
        <td>否</td>
        <td>默认 10</td>
    </tr>
    <tr>
        <td>page</td>
        <td>分页</td>
        <td>否</td>
        <td>默认 1</td>
    </tr>        
</table>

***

###### 保存或更新职位

> `保存或更新简历，jobId存在则为更新，否则保存`

> `/team/saveOrUpdateJob`

> `POST`

> `{status:0,msg:'成功'}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>电话号码</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>jobId</td>
        <td>职位ID</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>title</td>
        <td>标题</td>
        <td>是</td>
        <td></td>
    </tr>  
    <tr>
        <td>jobTypeId</td>
        <td>类型id</td>
        <td>是</td>
        <td>多个以逗号分隔</td>
    </tr>
    <tr>
        <td>endDateStr</td>
        <td>截止日期</td>
        <td>是</td>
        <td></td>
    </tr> 
    <tr>
        <td>needCount</td>
        <td>招聘人数</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>salary</td>
        <td>薪水</td>
        <td>是</td>
        <td></td>
    </tr>  
    <tr>
        <td>salaryUnit</td>
        <td>薪水单位</td>
        <td>否</td>
        <td>默认 元/时</td>
    </tr>
    <tr>
        <td>chargePeriod</td>
        <td>结算周期</td>
        <td>是</td>
        <td></td>
    </tr> 
    <tr>
        <td>chargeType</td>
        <td>结算类型</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>jobTagId</td>
        <td>标签id</td>
        <td>否</td>
        <td>多个以逗号分隔</td>
    </tr>  
    <tr>
        <td>jobStatus</td>
        <td>状态</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>description</td>
        <td>个人说明</td>
        <td>是</td>
        <td></td>
    </tr> 
    <tr>
        <td>regionId</td>
        <td>区域id</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>address</td>
        <td>详细地址</td>
        <td>是</td>
        <td></td>
    </tr>  
    <tr>
        <td>longitude</td>
        <td>经度</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>latitude</td>
        <td>纬度</td>
        <td>否</td>
        <td></td>
    </tr> 
    <tr>
        <td>nickname</td>
        <td>团队昵称</td>
        <td>是</td>
        <td></td>
    </tr> 
    <tr>
        <td>contacts</td>
        <td>团队负责人</td>
        <td>是</td>
        <td></td>
    </tr> 
    <tr>
        <td>contactInfo</td>
        <td>联系电话</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>isCanSmsApply</td>
        <td>是否可短信报名</td>
        <td>是</td>
        <td>可选项：Y/N</td>
    </tr>  
    <tr>
        <td>isCanPhone</td>
        <td>是否可电话咨询</td>
        <td>是</td>
        <td>可选项：Y/N</td>
    </tr>
    <tr>
        <td>contactEmail</td>
        <td>电子邮件</td>
        <td>是</td>
        <td></td>
    </tr>                   
</table>

***

###### 更新职位状态

> `/team/updateJobStatus`

> `POST`

> `{status:0,msg:'成功'}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>电话号码</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>jobId</td>
        <td>职位id</td>
        <td>是</td>
        <td></td>
    </tr> 
    <tr>
        <td>status</td>
        <td>状态</td>
        <td>是</td>
        <td>expired(已过期),updating(正在更新),done(已招满),cancel(撤销)</td>
    </tr> 
</table>

***

###### 我的收藏列表

> `团队的收藏，可能为个人(person)，团队(team)，或者职位(job)`

> `/team/myFavoriteList`

> `avatar字段为头像图片key值`

> `POST`

> `{status:0,data:[{id:1,itemType:'person',itemId:2,nickname:'李灵黛',score:200,level:'2',avatar:'sdkfjs.png',isCertify:'N',school:'南京财经大学',readCount:80,jobType[{id:1,name:'销售'},{id:2,name:'临时工'}]},{xxx},{xxx}]}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>电话号码</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>pageSize</td>
        <td>分页</td>
        <td>否</td>
        <td>默认 10</td>
    </tr>
    <tr>
        <td>page</td>
        <td>分页</td>
        <td>否</td>
        <td>默认 1</td>
    </tr> 
</table>

***

###### 删除我的收藏

> `/team/deleteFavorite`

> `POST`

> `{status:0,msg:'成功'}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>电话号码</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>favoriteId</td>
        <td>收藏id</td>
        <td>是</td>
        <td></td>
    </tr>
</table>

***

###### 我的消息列表

> `type分为:邀请面试 II,申请面试 AI,申请入团 AT,邀请入团 IT`

> `status分为:拒绝 DENY,通过 APPROVE 申请 APPLY`

> `/team/myNotificationList`

> `POST`

> `{status:0,data:[{id:1,type:'II',to:{id:1,type:'team',name:'Tear团队'},status:'DENY',dateTime:'2015-03-31 20:20:02',},{id:2,type:'AI',from:{id:1,type:'person',name:'顾莫言'},status:'APPLY'},{xxx}]}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>电话号码</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>pageSize</td>
        <td>分页</td>
        <td>否</td>
        <td>默认 10</td>
    </tr>
    <tr>
        <td>page</td>
        <td>分页</td>
        <td>否</td>
        <td>默认 1</td>
    </tr> 
</table>

***

###### 处理面试申请

> `status分为:拒绝 DENY,通过 APPROVE 申请 APPLY`

> `/team/processInterviewApply`

> `POST`

> `{status:0,msg:'成功'}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>电话号码</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>applyId</td>
        <td>申请ID</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>status</td>
        <td>是否同意</td>
        <td>是</td>
        <td>APPROVE 同意，DENY 拒绝</td>
    </tr> 
</table>

***

###### 申请认证

> `/team/applyCertify`

> `POST`

> `{status:0,msg:'成功'}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>电话号码</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>ownerIdPic</td>
        <td>身份证</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>workIdPic</td>
        <td>工作证</td>
        <td>是</td>
        <td></td>
    </tr> 
</table>

***

###### 添加团队照片

> `/team/addPic`

> `POST`

> `{status:0,msg:'成功'}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>电话号码</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>url</td>
        <td>照片</td>
        <td>是</td>
        <td></td>
    </tr>
</table>

***

###### 获取团队照片列表

> `/team/getPicList`

> `url字段为图片key值`

> `POST`

> `{status:0,data:[{id:1,title:'10.1游玩',url:'sfsd.png'},{xxx},{xxx}]}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>电话号码</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>pageSize</td>
        <td>分页</td>
        <td>否</td>
        <td>默认10</td>
    </tr> 
    <tr>
        <td>page</td>
        <td>分页</td>
        <td>否</td>
        <td>默认1</td>
    </tr> 
</table>

***

###### 删除团队照片

> `/team/deletePic`

> `POST`

> `{status:0,msg:'成功'}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>电话号码</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>picId</td>
        <td>照片id</td>
        <td>是</td>
        <td></td>
    </tr>
</table>

***

###### 获取团队成员列表

> `/team/getMemberList`

> `avatar字段为头像图片key`

> `POST`

> `{status:0,data:[{id:1,name:'顾莫言',avatar:'aaaa.png'},{xxx},{xxx}]}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>电话号码</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>pageSize</td>
        <td>分页</td>
        <td>否</td>
        <td>默认10</td>
    </tr> 
    <tr>
        <td>page</td>
        <td>分页</td>
        <td>否</td>
        <td>默认1</td>
    </tr> 
</table>

***

###### 删除团队成员

> `/team/deleteMember`

> `POST`

> `{status:0,msg:'成功'}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>电话号码</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>memberId</td>
        <td>照片id</td>
        <td>是</td>
        <td></td>
    </tr>
</table>

***
###### 团队第三方登录绑定

> `/team/thirdPartyBind`

> `POST`

> `{status:0,msg:'成功'}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>电话号码</td>
        <td>是</td>
        <td>待绑定的手机号码</td>
    </tr>
    <tr>
        <td>thirdPartyType</td>
        <td>第三方登录类型</td>
        <td>是</td>
        <td>如，qq,weibo,weixin等</td>
    </tr>
    <tr>
        <td>uniqueId</td>
        <td>第三方登录唯一Id</td>
        <td>是</td>
        <td></td>
    </tr>
</table>

***
###### 团队第三方登录

> `/team/thirdPartyLogin`

> `POST`

> `{status:0,msg:'成功'}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>thirdPartyType</td>
        <td>第三方登录类型</td>
        <td>是</td>
        <td>如，qq,weibo,weixin等</td>
    </tr>
    <tr>
        <td>uniqueId</td>
        <td>第三方登录唯一Id</td>
        <td>是</td>
        <td></td>
    </tr>
</table>

***


###### 我的评价

> `/person/myCommentList`

> `avatar字段为 图片key值`

> `POST`

> `{status:0,data:[{id:1,content:'工作态度认真，按时完成公司的任务',author:{type:'merchant',id:1,name:'南京泰邦人力资源公司',avatar:'imgKey'},createTime:'2015-04-01 10:00:00'},{id:2,content:'老板人很好，合作很愉快',author:{type:'merchant',id:1,name:'南京硕高信息技术有限公司',avatar:'imgKey'},createTime:'2015-04-01 10:00:00'},{xxx}]}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>电话号码</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>type</td>
        <td>评论类型</td>
        <td>是</td>
        <td>可选项，been: 被评价, do: 评价</td>
    </tr>
    <tr>
        <td>pageSize</td>
        <td>分页</td>
        <td>否</td>
        <td>默认 10</td>
    </tr>
    <tr>
        <td>page</td>
        <td>分页</td>
        <td>否</td>
        <td>默认 1</td>
    </tr> 
</table>

***
