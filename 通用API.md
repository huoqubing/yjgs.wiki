###### 获取引导页列表

> `/common/getSplashList`

> `POST`

> `{
>       status:0,
>       data:[
>           {
>               id:1,
>               type:'android',
>               picKey:'abXdfj',
>               displayOrder:1
>           },
>           {
>               xxx
>           },
>           {
>               xxx
>           }
>       ]
>   }`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>clientType</td>
        <td>客户端类型</td>
        <td>否</td>
        <td>android/ios6/ios7</td>
    </tr>
</table>

***

###### 获取首页广告列表

> `type字段暂只支持web，即点击后，跳转一web页面`

> `/common/getAdvertisementList`

> `POST`

> `{status:0,data:[{id:1,type:'web',picKey:'abXdfj.png',displayOrder:1,url:'www.baidu.com'},{xxx},{xxx}]}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>regionId</td>
        <td>区域ID</td>
        <td>否</td>
        <td>选取默认广告</td>
    </tr>
</table>

***

###### 获取注册验证码

> `/common/getRegisterSmsCode`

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
        <td>加密</td>
    </tr>
    <tr>
        <td>type</td>
        <td>客户类型</td>
        <td>是</td>
        <td>merchant(企业)/team(团体)/person(个人)</td>
    </tr>
</table>

***

###### 验证注册验证码

> `通过验证后，会在response的header中写入一token。后续设置密码请求，需传入该token，服务器端会对该token的合法性进行验证`

> `/common/checkRegisterSmsCode`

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
        <td>type</td>
        <td>注册类型</td>
        <td>是</td>
        <td>merchant(企业)/team(团体)/(person)个人</td>
    </tr>
    <tr>
        <td>smsCode</td>
        <td>注册验证码</td>
        <td>是</td>
        <td></td>
    </tr>    
</table>

***

###### 设置密码

> `/common/setPassword`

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
        <td>type</td>
        <td>注册类型</td>
        <td>是</td>
        <td>merchant(企业)/team(团体)/(person)个人</td>
    </tr>
    <tr>
        <td>smsCode</td>
        <td>验证码</td>
        <td>是</td>
        <td></td>
    </tr>  
    <tr>
        <td>password</td>
        <td>密码</td>
        <td>是</td>
        <td>对称加密</td>
    </tr>    
</table>

***

###### 登录

> `登录成功后，服务端会生成一token，唯一代表该用户，并把该token写入response的header中。后续请求，需传入该token，服务器端会对该token的合法性进行验证`

> `/common/login`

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
        <td>type</td>
        <td>注册类型</td>
        <td>是</td>
        <td>merchant(企业)/team(团体)/(person)个人</td>
    </tr>
    <tr>
        <td>password</td>
        <td>加密后的密码</td>
        <td>是</td>
        <td>对称加密</td>
    </tr>    
</table>

***

###### 获取找回密码验证码

> `/common/getFindPasswordSmsCode`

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
        <td>对称加密</td>
    </tr>    
    <tr>
        <td>type</td>
        <td>注册类型</td>
        <td>是</td>
        <td>merchant(企业)/team(团体)/(person)个人</td>
    </tr>
</table>

***

###### 重设密码

> `/common/resetPassword`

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
        <td>type</td>
        <td>注册类型</td>
        <td>是</td>
        <td>merchant(企业)/team(团体)/(person)个人</td>
    </tr>
    <tr>
        <td>smsCode</td>
        <td>验证码</td>
        <td>是</td>
        <td></td>
    </tr>    
    <tr>
        <td>password</td>
        <td>新密码</td>
        <td>是</td>
        <td>对称加密</td>
    </tr>    
</table>

***

###### 获取兼职类型列表

> `/common/getJobTypeList`

> `GET`

> `{status:0,data:[{id:1,name:'保安',code:'BA',color:'yellow'},{id:2,name:'礼仪',code:'LY',color:'red'},{xxx}]}`

***

###### 获取区域列表

> `/common/getRegionList`

> `POST`

> `{status:0,data:[{id:1,name:'江苏',parentId:1},{xxx},{xxx}]}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>parentId</td>
        <td>父级id</td>
        <td>是</td>
        <td>省级可传1</td>
    </tr>
</table>

***

###### 获取hot城市列表

> `/common/getHotCityList`

> `GET`

> `{status:0,data:[{id:1,name:'苏州',parentId:10},{id:5,name:'北京',parentId:-1},{xxx}]}`

***

###### 签到

> `/common/signIn`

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
        <td>type</td>
        <td>注册类型</td>
        <td>是</td>
        <td>merchant(企业)/team(团体)/(person)个人</td>
    </tr>
</table>

***

###### 获取快捷入口列表

> `首页快捷入口，点击后根据jobTagId，调用/common/getJobList获取兼职列表`

> `logo字段为图片的key，根据key通过/common/getFile/{key}可获取图片`

> `/common/getQuickJobTagList`

> `POST`

> `{status:0,data:[{id:1,code:'student',name:'学生兼职',displayOrder:1,color:'blue',logo:'adsfSD.png'},{xxx},{xxx}]}`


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
        <td>type</td>
        <td>注册类型</td>
        <td>是</td>
        <td>merchant(企业)/team(团体)/person(个人)</td>
    </tr>
</table>

***

###### 获取职位类型列表

> `/common/getJobTagList`

> `logo为图片key值`

> `POST`

> `{status:0,data:[{id:1,code:'student',name:'学生兼职',displayOrder:1,color:'blue',logo:'adsfSD.png'},{xxx},{xxx}]}`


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
        <td>type</td>
        <td>注册类型</td>
        <td>是</td>
        <td>merchant(企业)/team(团体)/person(个人)</td>
    </tr>
</table>

***

###### 获取兼职列表

> `/common/getJobList`

> `POST`

> `{status:0,data:[{id:1,title:'急招兼职律师',jobType:{Id:1,name:'礼仪',color:'red'},regionId:1,regionName:'建邺区',endDate:'2015-04-01',readCount:80,salary:'20.5',salaryUnit:'元/时',jobTag:[{id:1,code:'student',name:'学生兼职',color:'blue'},{id:2,code:'society',name:'社会兼职',color:'yellow'}]},{xxx},{xxx}]}`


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
        <td>type</td>
        <td>注册类型</td>
        <td>是</td>
        <td>merchant(企业)/team(团体)/person(个人)</td>
    </tr>
    <tr>
        <td>regionId</td>
        <td>区域</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>jobTypeId</td>
        <td>类型</td>
        <td>否</td>
        <td>保安,礼仪等</td>
    </tr> 
    <tr>
        <td>intelligent</td>
        <td>智能排序</td>
        <td>否</td>
        <td>distance(离我最近),time(发布时间)</td>
    </tr> 
    <tr>
        <td>jobTagId</td>
        <td>标签</td>
        <td>否</td>
        <td>student(学生兼职),team(团队兼职),characteristic(特色兼职),senior(高端兼职)</td>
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

###### 获取热门兼职列表

> `/common/getHotJobList`

> `POST`

> `{status:0,data:[{id:1,title:'急招兼职律师',jobType:{Id:1,name:'礼仪',color:'red'},regionId:1,regionName:'建邺区',endDate:'2015-04-01',readCount:80,salary:'20.5',salaryUnit:'元/时',jobTag:[{id:1,code:'student',name:'学生兼职',color:'blue'},{id:2,code:'society',name:'社会兼职',color:'yellow'}]},{xxx},{xxx}]}`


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
        <td>type</td>
        <td>注册类型</td>
        <td>是</td>
        <td>merchant(企业)/team(团体)/person(个人)</td>
    </tr>
    <tr>
        <td>regionId</td>
        <td>区域</td>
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

###### 获取可能感兴趣的兼职列表

> `/common/getMayInterestJobList`

> `POST`

> `{status:0,data:[{id:1,title:'急招兼职律师',jobType:{Id:1,name:'礼仪',color:'red'},regionId:1,regionName:'建邺区',endDate:'2015-04-01',readCount:80,salary:'20.5',salaryUnit:'元/时',jobTag:[{id:1,code:'student',name:'学生兼职',color:'blue'},{id:2,code:'society',name:'社会兼职',color:'yellow'}]},{xxx},{xxx}]}`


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
        <td>type</td>
        <td>客户类型</td>
        <td>是</td>
        <td>merchant(企业)/team(团体)/person(个人)</td>
    </tr>
    <tr>
        <td>regionId</td>
        <td>区域</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>searchType</td>
        <td>类别</td>
        <td>否</td>
        <td>system(系统推荐，默认),distance(附近)</td>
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

###### 获取兼职详情

> `/common/getJobDetail`

> `POST`

> `{status:0,data:{id:1,isFavorite:'true',poster:{id:1,type:'merchant',name:'南京硕高科技有限公司',score:'200',level:'1',avatar:'a.png',phone:'13813888888'},jobTag:[{id:1,code:'student',name:'学生兼职',color:'blue'},{id:2,code:'society',name:'社会兼职',color:'yellow'}],title:'急招兼职律师',jobType:{Id:1,name:'礼仪',color:'red'},regionId:1,regionName:'建邺区',endDate:'2015-04-01',readCount:80,needCount:6,salary:'120',salaryUnit:'元/时',description:'做事认真负责，服从管理',address:'南京河西万达广场F座',longitude:'30.132',latitude:'120.233',contacts:'高经理',contactInfo:'1391398888',contactEmail:'hujbn@163.com'}}`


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
        <td>type</td>
        <td>用户类型</td>
        <td>是</td>
        <td>merchant(企业)/team(团体)/person(个人)</td>
    </tr>
    <tr>
        <td>jobId</td>
        <td>兼职id</td>
        <td>是</td>
        <td></td>
    </tr>
                   
</table>

***

###### 收藏兼职

> `/common/saveFavoriteJob`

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
        <td>type</td>
        <td>用户类型</td>
        <td>是</td>
        <td>merchant(企业)/team(团体)/person(个人)</td>
    </tr>
    <tr>
        <td>jobId</td>
        <td>兼职id</td>
        <td>是</td>
        <td></td>
    </tr>
                   
</table>

***

###### 收藏团队/个人

> `/common/saveFavorite`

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
        <td>type</td>
        <td>用户类型</td>
        <td>是</td>
        <td>merchant(企业)/team(团体)</td>
    </tr>
    <tr>
        <td>favoriteType</td>
        <td>收藏类型</td>
        <td>是</td>
        <td>person(个人)/team(团体)</td>
    </tr>
    <tr>
        <td>itemId</td>
        <td>收藏项目的id</td>
        <td>是</td>
        <td></td>
    </tr>
                   
</table>

***

###### 申请兼职

> `/common/applyJob`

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
        <td>type</td>
        <td>用户类型</td>
        <td>是</td>
        <td>merchant(企业)/team(团体)/person(个人)</td>
    </tr>
    <tr>
        <td>jobId</td>
        <td>兼职id</td>
        <td>是</td>
        <td></td>
    </tr>
                   
</table>

***

###### 评论兼职

> `/common/commentJob`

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
        <td>type</td>
        <td>用户类型</td>
        <td>是</td>
        <td>merchant(企业)/team(团体)/person(个人)</td>
    </tr>
    <tr>
        <td>jobId</td>
        <td>兼职id</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>content</td>
        <td>评论内容</td>
        <td>是</td>
        <td></td>
    </tr>
                   
</table>

***

###### 获取预设投诉列表

> `/common/getPreparedComplaintList`

> `GET`

> `{status:0,data:[{id:1,code:'notMatch',content:'与发布的内容不符'},{id:2,code:'other',content:'其他投诉'},{xxx}]}`

***

###### 投诉兼职

> `/common/complaintJob`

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
        <td>type</td>
        <td>用户类型</td>
        <td>是</td>
        <td>merchant(企业)/team(团体)/person(个人)</td>
    </tr>
    <tr>
        <td>jobId</td>
        <td>兼职id</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>content</td>
        <td>评论内容</td>
        <td>是</td>
        <td></td>
    </tr>
                   
</table>

***

###### 获取求职简历列表

> `/common/getCVList`

> `avatar字段为头像图片key值`

> `POST`

> `{status:0,data:[{ownerType:'person',ownerId:2,ownerPhone:'13813888888',nickname:'小黛',score:200,level:'1',avatar:'sdkfjs.png',isCertify:'N',school:'南京财经大学',readCount:80,jobType[{id:1,name:'销售'},{id:2,name:'临时工'}]},{xxx},{xxx}]}`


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
        <td>type</td>
        <td>用户类型</td>
        <td>是</td>
        <td>merchant(企业)/team(团体)/person(个人)</td>
    </tr>
    <tr>
        <td>regionId</td>
        <td>区域</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>jobTypeId</td>
        <td>类型</td>
        <td>否</td>
        <td>保安,礼仪等</td>
    </tr> 
    <tr>
        <td>intelligent</td>
        <td>智能排序</td>
        <td>否</td>
        <td>distance(离我最近),time(发布时间)</td>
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

###### 检查更新

> `/common/checkVersion`

> `POST`

> `{status:0,data:{isNeed:'Y',clientType:'android',type:'url',fileKey:'xxxx.apk'}}`

> `如果type字段为url，则fileKey字段为一下载url，如果type为key，则需根据fileKey通过/common/getFile/{fileKey}来获取文件`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>type</td>
        <td>客户类型</td>
        <td>是</td>
        <td>merchant(企业)/team(团体)/person(个人)</td>
    </tr>
    <tr>
        <td>clientType</td>
        <td>客户端类型</td>
        <td>是</td>
        <td>ios6/ios7/android</td>
    </tr> 
    <tr>
        <td>version</td>
        <td>当前版本</td>
        <td>是</td>
        <td></td>
    </tr>       
</table>

***

###### 关于我们

> `/common/moreInfo`

> `POST`

> `{status:0,data:{phone:'1381388888',email:'jianggong@163.com',content:'介绍有兼公社...',customerServicePhone:'1391398888'}}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>type</td>
        <td>客户类型</td>
        <td>是</td>
        <td>merchant(企业)/team(团体)/person(个人)</td>
    </tr>
    <tr>
        <td>clientType</td>
        <td>客户端类型</td>
        <td>否</td>
        <td>ios6/ios7/android</td>
    </tr> 
    <tr>
        <td>version</td>
        <td>当前版本</td>
        <td>否</td>
        <td></td>
    </tr>       
</table>

***

###### 意见反馈

> `/common/feedback`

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
        <td>email</td>
        <td>电子邮箱</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>type</td>
        <td>客户类型</td>
        <td>是</td>
        <td>merchant(企业)/team(团体)/person(个人)</td>
    </tr>
    <tr>
        <td>clientType</td>
        <td>客户端类型</td>
        <td>是</td>
        <td>ios6/ios7/android</td>
    </tr> 
    <tr>
        <td>version</td>
        <td>当前版本</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>content</td>
        <td>内容</td>
        <td>是</td>
        <td></td>
    </tr>            
</table>

***


###### 保存评价

> `/common/saveComment`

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
        <td>type</td>
        <td>客户类型</td>
        <td>是</td>
        <td>merchant(企业)/team(团体)/person(个人)</td>
    </tr>
    <tr>
        <td>toType</td>
        <td>被评论人类型</td>
        <td>是</td>
        <td>merchant(企业)/team(团体)/person(个人)</td>
    </tr> 
    <tr>
        <td>toId</td>
        <td>被评论人id</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>content</td>
        <td>内容</td>
        <td>是</td>
        <td></td>
    </tr>            
</table>

***

###### 给我们评价

> `/common/commentUS`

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
        <td>否</td>
        <td>未登录状态，可不传该参数</td>
    </tr>  
    <tr>
        <td>type</td>
        <td>客户类型</td>
        <td>是</td>
        <td>merchant(企业)/team(团体)/person(个人)</td>
    </tr>
    <tr>
        <td>clientType</td>
        <td>客户端类型</td>
        <td>是</td>
        <td>ios6/ios7/android</td>
    </tr> 
    <tr>
        <td>version</td>
        <td>当前版本</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>content</td>
        <td>内容</td>
        <td>是</td>
        <td></td>
    </tr>            
</table>

***

###### 我的积分

> `/common/myScore`

> `POST`

> `{status:0,data:{score:450,level:'4',haveSignIn:55889,continueDays:3}}`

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
        <td>type</td>
        <td>客户类型</td>
        <td>是</td>
        <td>merchant(企业)/team(团体)/person(个人)</td>
    </tr>
</table>

***


###### 积分规则

> `/common/scoreRule`

> `POST`

> `{status:0,data:{rule:'签到一次可得10点积分'}}`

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
        <td>type</td>
        <td>客户类型</td>
        <td>是</td>
        <td>merchant(企业)/team(团体)/person(个人)</td>
    </tr>
</table>

***
###### 我的系统设置

> `/common/mySetting`

> `POST`

> `{status:0,data:{sound:'Y',shake:'Y',push:'N',newMsgAlert:'N',alertSignIn:'Y'}}`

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
        <td>type</td>
        <td>客户类型</td>
        <td>是</td>
        <td>merchant(企业)/team(团体)/person(个人)</td>
    </tr>
</table>

***


###### 更新系统设置

> `/common/updateSetting`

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
        <td>type</td>
        <td>客户类型</td>
        <td>是</td>
        <td>merchant(企业)/team(团体)/person(个人)</td>
    </tr>
    <tr>
        <td>sound</td>
        <td>声音</td>
        <td>否</td>
        <td>默认N</td>
    </tr>
    <tr>
        <td>shake</td>
        <td>震动</td>
        <td>否</td>
        <td>默认N</td>
    </tr>
    <tr>
        <td>push</td>
        <td>推送</td>
        <td>否</td>
        <td>默认N</td>
    </tr>
    <tr>
        <td>newMsgAlert</td>
        <td>新消息提醒</td>
        <td>否</td>
        <td>默认N</td>
    </tr>
</table>

***


###### 更新是否提醒每天签到

> `/common/updateSignInAlertStatus`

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
        <td>type</td>
        <td>客户类型</td>
        <td>是</td>
        <td>merchant(企业)/team(团体)/person(个人)</td>
    </tr>
    <tr>
        <td>status</td>
        <td>是否提醒</td>
        <td>是</td>
        <td>Y/N</td>
    </tr>
</table>

***


###### 创建申请信息

> `/common/saveApplyInfo`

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
        <td>type</td>
        <td>用户类型</td>
        <td>是</td>
        <td>merchant(企业)/team(团体)/person(个人)</td>
    </tr>
    <tr>
        <td>applyType</td>
        <td>申请类型</td>
        <td>是</td>
        <td>邀请面试 II,申请面试 AI,申请入团 AT,邀请入团 IT</td>
    </tr>
    <tr>
        <td>toType</td>
        <td>客户类型</td>
        <td>是</td>
        <td>merchant(企业)/team(团体)/person(个人)</td>
    </tr>  
    <tr>
        <td>toId</td>
        <td>申请对象Id</td>
        <td>是</td>
        <td></td>
    </tr>       
</table>

***

###### 获取学校列表

> `/common/getSchoolList`

> `POST`

> `{status:0,data:[{id:1,name:'南京大学'},{id:2,name:'东南大学'},{xxx}]}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>regionId</td>
        <td>区域id</td>
        <td>是</td>
        <td></td>
    </tr>    
          
</table>

***

###### 更新头像

> `/common/updateAvatar`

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
        <td>type</td>
        <td>客户类型</td>
        <td>是</td>
        <td>merchant(企业)/team(团体)/person(个人)</td>
    </tr>
    <tr>
        <td>avatar</td>
        <td>头像key</td>
        <td>是</td>
        <td></td>
    </tr>
</table>

***

###### 上传文件

> `返回文件的key，后续可通过/common/getFile/{key} 接口来获取文件`

> `/common/uploadFile`

> `POST`

> `{status:0,data:{key:'xafdsdfs'}}`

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
        <td>type</td>
        <td>客户类型</td>
        <td>是</td>
        <td>merchant(企业)/team(团体)/person(个人)</td>
    </tr>       
    <tr>
        <td>file</td>
        <td>文件</td>
        <td>是</td>
        <td></td>
    </tr>           
</table>

***

###### 获取文件

> `根据文件key值来获取文件,该url最后部分为文件key`

> `/common/getFile/{key}`

> `GET`

> `返回文件流`

***
###### 发送留言

> `/common/sendMessage`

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
        <td>消息发送者手机号</td>
    </tr>    
    <tr>
        <td>recepientPhone</td>
        <td>手机号</td>
        <td>是</td>
        <td>消息接收者手机号</td>
    </tr>
    <tr>
        <td>content</td>
        <td>留言内容</td>
        <td>是</td>
        <td></td>
    </tr>
</table>

***
###### 获取留言

> `/common/retrieveMessage`

> `POST`

> `{"status":"0","msg":"成功","data":[{"content":"test","id":16,"recepientPhone":"17768055793","sendTime":1433508854991,"senderPhone":"13916283945"}]}`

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
        <td>当前用户手机号</td>
    </tr>    
    <tr>
        <td>senderPhone</td>
        <td>手机号</td>
        <td>是</td>
        <td>消息发送者手机号</td>
    </tr>
    <tr>
        <td>sendTime</td>
        <td>留言时间</td>
        <td>否</td>
        <td>毫秒值表示的时间戳，接口只返回该时间之后的留言，不带该属性时，从第一条留言开始返回</td>
    </tr>
    <tr>
        <td>pageSize</td>
        <td>分页大小</td>
        <td>否</td>
        <td>默认取10</td>
    </tr>
   <tr>
        <td>page</td>
        <td>页号</td>
        <td>否</td>
        <td>默认取第一页</td>
    </tr>
</table>

***
###### 获取留言条数

> `/common/getMsgCount`

> `POST`

> `{"status":"0","msg":"成功","data":{"msgcout":2}}`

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
        <td>当前用户手机号</td>
    </tr>    
    <tr>
        <td>senderPhone</td>
        <td>手机号</td>
        <td>是</td>
        <td>消息发送者手机号</td>
    </tr>
    <tr>
        <td>sendTime</td>
        <td>留言时间</td>
        <td>否</td>
        <td>毫秒值表示的时间戳，接口只返回该时间之后的留言条数，不带该属性时，返回所有留言条数</td>
    </tr>
 </table>

***

###### 删除单条消息

> `/common/deleteMessage`

> `POST`

> `{"status":"0","msg":"成功"}`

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
        <td>当前用户手机号</td>
    </tr>    
    <tr>
        <td>mId</td>
        <td>留言id</td>
        <td>是</td>
        <td></td>
    </tr>
 </table>

***
###### 清除与某用户的所有留言

> `/common/purgeMessage`

> `POST`

> `{"status":"0","msg":"成功","data":{"rows":2}}`

返回值中 rows 表示删除掉的行数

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
        <td>当前用户手机号</td>
    </tr>    
    <tr>
        <td>senderPhone</td>
        <td>手机号</td>
        <td>是</td>
        <td>对方手机号</td>
    </tr>
 </table>

***

