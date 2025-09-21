
FROM python:3.11-bullseye

RUN pip install --upgrade pip
RUN pip install uv

# excel-mcp-serverのクローンとインストール
RUN git clone https://github.com/haris-musa/excel-mcp-server.git && \
    cd excel-mcp-server && \
    pip install .
    
WORKDIR /workspace
