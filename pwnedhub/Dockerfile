FROM python:3.10-slim

ENV BUILD_DEPS="gcc libffi-dev libmariadb-dev pkg-config"
ENV RUNTIME_DEPS="firefox-esr"
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

RUN mkdir -p /src
WORKDIR /src
ADD ./REQUIREMENTS.txt /src/REQUIREMENTS.txt

RUN apt-get update && \
    apt-get install -y --no-install-recommends $BUILD_DEPS $RUNTIME_DEPS && \
    pip install --no-cache-dir --upgrade pip && \
    pip install --no-cache-dir -r REQUIREMENTS.txt && \
    apt-get purge -y $BUILD_DEPS && \
    apt-get autoremove -y && \
    rm -rf /var/lib/apt/lists/*