## 环境准备
### 1. 安装python
python版本建议3.12及以上

### 2. 安装依赖包
`pip install --no-index --find-links packages -r requirements.txt`

## 运行方式
### 启动zhiyong
执行script目录下startup_zhiyong脚本

### 执行评测
执行script目录eval脚本

### 评测配置说明
配置文件路径: config/default_config.yaml
- eval.dataset: 评测数据集，不配置缺省执行所有数据集
- solver.workspace-dir: zhiyong的workspace目录，涉及skill文件操作在此目录进行
- solver.browser.win-title: 浏览器标题
- graders: 裁判模型
