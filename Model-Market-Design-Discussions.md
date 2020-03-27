### 2020-03-27 讨论结论

<img width="425" alt="802CFE9D-CE6E-489B-96C3-F2F91FEAFB39" src="https://user-images.githubusercontent.com/13348433/77728428-72d07e00-7037-11ea-9a31-6601ab737b64.png">

1. 增加ER图，解释核心概念和相关联系
   
1. 以上ER图中，更新trained model 指向 model definition，关系为1:1，增加user到trained model的关系， account改为user概念
1. 增加organization的概念
1. sqlflowserver不绑定model market的地址，由client提交的SQL确定。默认的model market的地址为公开model market（如 models.sqlflow.org/... ），如果指定其他地址则使用指定的地址，如（models.yourcompany.com/...)
1. 执行SQLFLOW PUBLISH命令发布模型，如果是在类似Dataworks环境，则已经包含用户认证信息，使用用户认证信息发布，如果发布到公网，需要用户输入用户名密码，认证后发布
1. 每个model definition需要有一个SQL statement的例子，方便使用
1. sqlflow部署和model market部署解耦合
1. trained model是否需要单独记录版本号？（用name区别；用name + version区别；用name + tag区别）