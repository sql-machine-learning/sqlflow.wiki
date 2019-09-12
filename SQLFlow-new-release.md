人员配置：

任务 | 负责人
-- | --
Hive平台对接 | @YanXu @WeiChuan @ChenXiang 
AntXGBoost | @LueWei @WenJing 
模型可解释性(SHAP) | @WeiChuan @YangYang
Clustering Model | @Wenjing @Chenxiang @YanXu
XGboost | @YanXu @Wuyi


TODO(8.28～9.27)

任务 | 负责人 | 状态 | DDL
-- | -- | -- | -- 
AntXGBoost 对接 hive 权限配置 | @luewei | DONE, PR: https://github.com/sql-machine-learning/sqlflow/pull/729 | 8.28
SQLFlow on Hive tutorial | |  | 
Tensorflow tutorial | @yangyang
dmlc/xgboost tutorial |  @yanxu 
Analyze Tutorial | @weichuan | 
优化文档目录结构 | @wuyi |
[bug] HiveDBWriter mismatch hive table schema | @yanxu | DONE, https://github.com/sql-machine-learning/sqlflow/issues/756 | 9.2
[bug] select prediction result table of antxgboost failed | @yanxu | DONE, https://github.com/sql-machine-learning/sqlflow/issues/770 | 9.5
AntXGBoost Tutorial | @luewei  | DONE, https://github.com/sql-machine-learning/sqlflow/pull/772
Tensorflow & XGBoost 模型训练/预测 在 DiDi 验证全流程 <br> 1. 基于公开数据集Iris <br> 2. 基于私有数据集 | @chenxiang | DataSource=Hive, ModelDir为本地目录的 DNN 模型验证已经通过 <br> DataSource=Hive, ModelDir为本地目录的 XGBoost 模型验证通过90%, prediction写入Hive时存在问题. 记入[Issue-755](https://github.com/sql-machine-learning/sqlflow/issues/755) | 09.04
SHAP codegen | @weiguoz | reviewing [PR:762](https://github.com/sql-machine-learning/sqlflow/pull/762) |
Clustering 设计文档 | @wenjing| DONE, https://github.com/sql-machine-learning/sqlflow/pull/737 | 9.3
Clustering codegen | @chenxiang | https://github.com/sql-machine-learning/sqlflow/issues/768
Clustering SQLFlow models | @chenxiang | 
Clustering 模型训练/预测 在 Didi 验证全流程  | @chenxiang | - |
Clustering Tutorial | - | 
SQLFlow 用户文档重新梳理 |  | - | 
SQLFlow Playground on Aliyun | | | 
Prepare the public dataset for DiDi case | | | 9.13
A Docker image with the public dataset and DiDi demo | | |
xgboost train codegen  | @yanxu | DONE,https://github.com/sql-machine-learning/sqlflow/issues/749 | 9.4
xgboost pred codegen | @wuyi |DONE, https://github.com/sql-machine-learning/sqlflow/pull/789| 9.6
verify with SHAP | @yanxu |DONE, https://github.com/sql-machine-learning/sqlflow/pull/790| 9.6



