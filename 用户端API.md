
###### 更新个人信息

> `/person/updateProfile`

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
        <td>realName</td>
        <td>真实姓名</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>gender</td>
        <td>性别</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>birthday</td>
        <td>生日</td>
        <td>是</td>
        <td>yyyy-MM-dd</td>
    </tr>    
    <tr>
        <td>contactInfo</td>
        <td>电话</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>email</td>
        <td>邮箱</td>
        <td>是</td>
        <td></td>
    </tr>                
</table>

***


###### 获取个人信息

> `/person/getProfile`

> `POST`

> `{status:0,data:{id:1,realName:'王小二',score:200,level:'2',avatar:'sfdlj.png',email:'youjiangongshe@qq.com',birthday:'2013-08-08',gender:'男',phone:'1381388888'}}`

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

###### 获取简历详情

> `/person/getCVDetail`

> `avatar字段 为头像图片key值`

> `POST`

> `{status:0,data:[{ownerType:'person',ownerId:2,ownerPhone:'1381388888',nickname:'王二丫',gender:'女',realName:'李灵黛',email:'youjiangongshe@qq.com',qq:'1234567',phone:'1391398888',age:22,height:165,regionName:'江苏 南京',score:200,level:'2',avatar:'sdfsdf.png',isCertify:'N',schoolName:'南京大学',jobType[{id:1,name:'销售'},{id:2,name:'临时工'}]},{xxx},{xxx}],introduce:'工作积极认真，细心负责，熟练运用办公软件...',experience:'本人自毕业以来曾在手机店担任营业员...'}`


<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>cvId</td>
        <td>简历id</td>
        <td>是</td>
        <td></td>
    </tr>
</table>

***

###### 保存或更新简历

> `保存或更新简历，cvId存在则为更新，否则保存`

> `/person/saveOrUpdateCV`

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
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>cvId</td>
        <td>简历id</td>
        <td>否</td>
        <td></td>
    </tr>    
    <tr>
        <td>freeTime</td>
        <td>空闲时间表</td>
        <td>是</td>
        <td></td>
    </tr>  
    <tr>
        <td>jobTypeId</td>
        <td>求职意向</td>
        <td>是</td>
        <td>多个以逗号分隔</td>
    </tr>
    <tr>
        <td>expSalary</td>
        <td>期望薪资</td>
        <td>否</td>
        <td></td>
    </tr>  
    <tr>
        <td>nickname</td>
        <td>昵称</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>realName</td>
        <td>真实姓名</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>gender</td>
        <td>性别</td>
        <td>是</td>
        <td></td>
    </tr>  
    <tr>
        <td>height</td>
        <td>身高</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>birthdayStr</td>
        <td>出生年月</td>
        <td>否</td>
        <td>yyyy-MM-dd</td>
    </tr>  
    <tr>
        <td>regionId</td>
        <td>区域</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>schoolId</td>
        <td>学校</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>email</td>
        <td>邮箱</td>
        <td>是</td>
        <td></td>
    </tr>  
    <tr>
        <td>qq</td>
        <td>qq</td>
        <td>否</td>
        <td></td>
    </tr> 
    <tr>
        <td>introduce</td>
        <td>自我评价</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>experience</td>
        <td>工作经验</td>
        <td>是</td>
        <td></td>
    </tr>                        
</table>

***

###### 我的收藏列表

> `/person/myFavoriteList`

> `POST`

> `{status:0,data:[{id:1,itemType:'job',itemId:2,title:'急招兼职律师',jobType:{Id:1,name:'礼仪',color:'red'},regionId:1,regionName:'建邺区',endDate:'2015-04-01',readCount:80,salary:'20.5',salaryUnit:'元/时',jobTag:[{id:1,code:'student',name:'学生兼职',color:'blue'},{id:2,code:'society',name:'社会兼职',color:'yellow'}]},{xxx},{xxx}]}`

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

> `/person/deleteFavorite`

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

> `/person/myNotificationList`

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

###### 处理面试/入团邀请

> `status分为:拒绝 DENY,通过 APPROVE 申请 APPLY`

> `/person/processInterviewApply`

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


###### 删除评论

> `/person/deleteComment`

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
        <td>commentId</td>
        <td>评论id</td>
        <td>是</td>
        <td></td>
    </tr>
</table>

***
###### 用户第三方登录绑定

> `/person/thirdPartyBind`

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
###### 用户第三方登录

> `/person/thirdPartyLogin`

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