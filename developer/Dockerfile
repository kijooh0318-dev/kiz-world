# devKiz Developer Sandbox Dockerfile
# AI Agent가 코딩 작업을 수행하는 독립된 가변적 환경

ARG BASE_IMAGE=python:3.11-slim
FROM ${BASE_IMAGE}

# 파라미터 (FROM 이후 재사용)
ARG INSTALL_OPENCODE="true"
ARG INSTALL_CLAUDE_CODE="true"

# 시스템 필수 패키지 설치
RUN apt-get update && apt-get install -y --no-install-recommends \
    git \
    curl \
    ca-certificates \
    build-essential \
    procps \
    && rm -rf /var/lib/apt/lists/*

# Node.js 설치 (OpenCode, Claude Code 구동을 위해 필수)
RUN curl -fsSL https://deb.nodesource.com/setup_20.x | bash - \
    && apt-get install -y nodejs \
    && rm -rf /var/lib/apt/lists/*

# 작업 디렉토리 설정
WORKDIR /workspace

# AI 코딩 툴 설치
# 1. OpenCode (https://github.com/opencode-ai/opencode)
RUN if [ "$INSTALL_OPENCODE" = "true" ]; then \
        npm install -g opencode-ai; \
    fi

# 2. Claude Code (Anthropic official CLI)
RUN if [ "$INSTALL_CLAUDE_CODE" = "true" ]; then \
        npm install -g @anthropic-ai/claude-code; \
    fi

# 유틸리티: Bash 설정 (AI가 쓰기 편하게)
RUN echo 'PS1="\[\e[32m\]devkiz-sandbox \[\e[m\]\w \$ "' >> /root/.bashrc

# 환경 변수 설정
ENV PYTHONPATH=/workspace
ENV LANG=C.UTF-8
ENV LC_ALL=C.UTF-8

# 샌드박스가 바로 꺼지지 않도록 대기
CMD ["tail", "-f", "/dev/null"]
