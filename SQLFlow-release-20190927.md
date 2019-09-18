## 人员配置

任务 | 负责人
-- | --
Hive平台对接 | @YanXu @WeiChuan @ChenXiang 
AntXGBoost | @LueWei @WenJing 
模型可解释性(SHAP) | @WeiChuan @YangYang
Clustering Model | @Wenjing @Chenxiang @YanXu
XGboost | @YanXu @Wuyi

## TODO
| 类型 | 任务 | 负责人 | 状态 | DDL |
| -- | -- | -- | -- | -- |
| DOC | ~~run SQLFlow on AliYun~~ | | [issue: #836](https://github.com/sql-machine-learning/sqlflow/issues/836)| | 
| DOC | Add Predict and Analyze in UserGuide | | [issue: #826](https://github.com/sql-machine-learning/sqlflow/issues/826) | | 
| DOC | Install SQLFlow using Docker | | [issue: #849](https://github.com/sql-machine-learning/sqlflow/issues/849)
| DOC | Quick Start(can use installation.md) | @wuyi | [issue: #832](https://github.com/sql-machine-learning/sqlflow/issues/832)| | 
| DOC | Credit Card Fraud Detection (DNN Classifier) | @wuyi |[issue: #833](https://github.com/sql-machine-learning/sqlflow/issues/833) | | 
| DOC | run SQLFlow with MaxCompute | |[issue: #834](https://github.com/sql-machine-learning/sqlflow/issues/834) | | 
| DOC | run SQLFlow with Hive via HiveServer2 | @yanxu | [issue: #835](https://github.com/sql-machine-learning/sqlflow/issues/835)| | 
| DOC | dmlc/xgboost tutorial | @yanxu |DONE, [PR: 820](https://github.com/sql-machine-learning/sqlflow/pull/820) | 9.16 |
| DOC | Analyze Tutorial | @weichuan | WIP, [PR: 801](https://github.com/sql-machine-learning/sqlflow/pull/801) | 09.16 |
| DOC | Clustering Tutorial | @wenjing | | 09.18 | 
| DOC | 优化文档目录结构 | @wuyi | WIP, [PR: 821](https://github.com/sql-machine-learning/sqlflow/pull/821) | |
| DOC | SQLFlow 用户文档重新梳理 | @yanxu | [Discussion](https://github.com/sql-machine-learning/sql-machine-learning.github.io/issues/63#issuecomment-531766460) | |
| DOC | update home page: [sqlflow.org](http://sqlflow.org) | @weichuan | | |
| DOC | write a blog on [medium](https://medium.com) about this release | @wangyi | | |
| DEV | Tensorflow & XGBoost 模型训练/预测 在 DiDi 验证全流程 <br> 1. 基于公开数据集Iris <br> 2. 基于私有数据集 | @chenxiang | DataSource=Hive, ModelDir为本地目录的 DNN 模型验证已经通过 <br> DataSource=Hive, ModelDir为本地目录的 XGBoost 模型验证通过90%, prediction写入Hive时存在问题. [issue-755](https://github.com/sql-machine-learning/sqlflow/issues/755) | 09.04 |
| DEV | Clustering codegen | @chenxiang | [issue: 768](https://github.com/sql-machine-learning/sqlflow/issues/768) | 09.18 |
| DEV | Clustering SQLFlow models | @chenxiang | | |
| DEV | Clustering 模型训练/预测 在 Didi 验证全流程  | @chenxiang | | |
| DEV | SQLFlow Playground on Aliyun | | | |
| Release | Prepare the public dataset for DiDi case | @Jeremy | | 9.13 |
| Release | A Docker image with the public dataset and DiDi demo | @wenjing | |9.20 |
| Release | create a tag | @wuyi | branch: [release-0.1](https://github.com/sql-machine-learning/sqlflow/tree/release-0.1) | |
| Release | show demo | | | |

## Done
| 任务 | 负责人 | 状态 |
| -- | -- | -- |
| AntXGBoost 对接 hive 权限配置 | @luewei | DONE, [PR: 729](https://github.com/sql-machine-learning/sqlflow/pull/729) |
| [bug] HiveDBWriter mismatch hive table schema | @yanxu | DONE, [PR: 756](https://github.com/sql-machine-learning/sqlflow/issues/756) |
| [bug] select prediction result table of antxgboost failed | @yanxu | DONE, https://github.com/sql-machine-learning/sqlflow/issues/770 |
| AntXGBoost Tutorial | @luewei  | DONE, [PR: 772](https://github.com/sql-machine-learning/sqlflow/pull/772) |
| SHAP codegen | @weiguoz | DONE, [PR: 798](https://github.com/sql-machine-learning/sqlflow/pull/798) |
| Design clustering | @wenjing| DONE, [PR: 737](https://github.com/sql-machine-learning/sqlflow/pull/737) |
| xgboost train codegen  | @yanxu | DONE, [issue: 749](https://github.com/sql-machine-learning/sqlflow/issues/749) |
| xgboost pred codegen | @wuyi |DONE, [PR: 789](https://github.com/sql-machine-learning/sqlflow/pull/789) |
| verify with SHAP | @yanxu |DONE, [PR: 790](https://github.com/sql-machine-learning/sqlflow/pull/790) |
