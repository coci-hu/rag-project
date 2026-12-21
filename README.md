# DocMind · PDF 语义检索实验

上传 PDF、切分文本、建立向量索引，再根据问题检索相关片段。当前是**本地单用户调试版本**。

技术栈：Flask / LangChain / FAISS / Sentence Transformers

[产品交互原型](https://github.com/coci-hu/docmind-prototype) · [Web 入口](app.py) · [依赖清单](requirements.txt)

## 当前能力

| 环节 | 实现 | 当前行为 |
|---|---|---|
| PDF 解析 | PyPDFLoader | 提取文本型 PDF |
| 文本切分 | RecursiveCharacterTextSplitter | 分块 500，重叠 50 |
| 向量检索 | all-MiniLM-L6-v2 + FAISS | 默认取前 3 个片段 |
| Web 返回 | rag_generate.py | 返回「调试模式」与上下文前 200 字符 |

当前 Web 路径**没有调用大模型**生成回答。`rag_core.generate_answer()` 中 `USE_LLM` 硬编码为 `False`；`rag_generate.py` 顶层的 `USE_LLM=True` 没有被使用，且该分支未导入 `ChatOpenAI`，直接打开会报错。`app.py` 也没有接入 `rag_langgraph.py`。

## 接口与调用链

| 路由 | 方法 | 说明 |
|---|---|---|
| `/` | GET | 返回 `index.html` |
| `/upload` | POST | 上传 PDF，落盘到 `uploads/`，建立索引 |
| `/chat` | POST | 检索并返回调试片段 |

```text
上传文本 PDF → 解析与分块 → 嵌入并建立 FAISS 索引
输入问题 → 检索相关片段 → 返回调试片段
```

`rag_langgraph.py` 是一张 `retrieve → generate` 的直线两节点图，导入时会读取 `test.pdf`。

## 页面展示

保留原项目截图，展示当时的页面布局；实际功能以当前代码为准。

![页面截图](https://github.com/user-attachments/assets/2086a45b-69be-423b-ad66-8c48e7ddcb93)

<details>
<summary>查看原产品目标架构</summary>

此图为目标设计，不表示其中所有能力已实现。

![目标架构](https://github.com/user-attachments/assets/7f07c640-3aa5-4b9b-96ae-5cef9e1f08d3)

</details>

## 本地运行

```bash
git clone https://github.com/coci-hu/rag-project.git
cd rag-project
python -m venv .venv
```

Windows PowerShell：

```powershell
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python app.py
```

macOS / Linux：

```bash
source .venv/bin/activate
python -m pip install -r requirements.txt
python app.py
```

访问 `http://127.0.0.1:5000`，上传一份小型文本 PDF，再提问。当前预期结果是带「调试模式」字样的检索片段。

依赖版本（`requirements.txt`）：Flask 3.1.3、langchain 0.2.6、langgraph 1.1.6、langchain-openai 0.1.14、sentence-transformers 2.2.2、faiss-cpu 1.13.2。langgraph 1.x 与 langchain 0.2.6 存在代际差异，干净环境安装需留意。首次运行会下载嵌入模型，调试返回不需要真实大模型 API。

外部服务的环境变量为 `MOONSHOT_API_KEY` 与 `MOONSHOT_BASE_URL`（当前调试链路不会用到）。

## 文件导航

| 文件 | 用途 |
|---|---|
| app.py | Flask 路由、上传与临时缓存 |
| index.html | 浏览器交互页 |
| rag_core.py | 解析、切分、索引、检索 |
| rag_generate.py | Web 使用的回答函数，当前为调试返回 |
| rag_langgraph.py、main.py | 其他实验入口，使用前需单独核验 |
| requirements.txt | 依赖清单 |
| test.pdf | 测试文档（约 2.8 MB） |

## 使用边界

- 固定 `user_id="default"`，所有访问者共享同一索引，重新上传会覆盖前一索引，仅适合本地单用户调试。
- 上传文件名直接参与保存路径，缺少文件名清理、路径约束、格式与大小校验。
- 索引在内存中，进程结束即丢失，没有用户隔离与持久化文档管理。
- OCR、答案引用、会话记忆与质量评估均未实现，不应按已有能力对外描述。

## 完善路线

| 顺序 | 工作 | 验收方式 |
|---|---|---|
| 1 | 整理可安装依赖 | 空虚拟环境安装，记录 Python 版本与启动结果 |
| 2 | 文件与输入校验 | 非 PDF、空内容、超大文件、空问题均有明确响应 |
| 3 | 真实生成与调试模式切换 | 缺配置有提示，超时可恢复，回答有资料依据 |
| 4 | 来源片段与页码 | 引用可对应原 PDF |
| 5 | 用户与文档隔离 | 两个会话上传不同文件，检索不串数据 |
| 6 | 评估图工作流 | 固定问题集比较相关性、无依据回答率、耗时与成本 |

## 许可

仓库未声明 License。
