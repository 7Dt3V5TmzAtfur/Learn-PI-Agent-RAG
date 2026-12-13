# pi-local-rag 使用说明

安装命令：pi install npm:pi-local-rag，项目级安装加 --local。

常用命令：
- /rag index <path>：为指定路径建立索引。
- /rag search <query>：执行混合检索，默认 alpha=0.4，即 0.4 权重给 BM25、0.6 权重给向量余弦相似度。
- /rag status：查看索引文件数、分块数与嵌入模型。
- /rag rebuild --force：强制重建全部索引。
- /rag clear：清空索引数据库。

嵌入模型为 Xenova/all-MiniLM-L6-v2，输出 384 维向量，首次使用需要下载约 23MB 模型文件。索引存储在 SQLite 数据库中，位置优先取 $PI_RAG_DIR，其次是当前目录下的 .pi/rag/。
