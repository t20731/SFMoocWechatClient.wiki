2018/11/16: Like/Unlike feature
前端:
   1.用户进入课程详情页面并且签到成功，可以给主讲人点击 喜欢 再次点击 取消喜欢
   2.用户签到成功后，24小时之内都能再次进入此课程喜欢或者取消喜欢（Nice to have）
后端：
   字段like已经添加在user_session_map里面，small int类型，0默认值表示不喜欢，1表示喜欢
   1.提供2个API给前端调用
    喜欢 post userId, sessionId, like为1 参数 到 /session/like 后台更新user_session_map表like字段为1
    不喜欢 post userId, sessionId, like为0  参数 到 /session/like 后台更新user_session_map表like字段为0
    后台like方法依次在SessionController, SessionServive/SessionServiceImpl, SessionDAO/SessionDAOImpl中实现并调试通过
  