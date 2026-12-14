FROM python:3.11 AS build-base-python

COPY --from=ghcr.io/astral-sh/uv:0.12.5 /uv /uvx /bin/

WORKDIR /app

ENV UV_COMPILE_BYTECODE=1 \
    UV_LINK_MODE=copy \
    UV_PYTHON_DOWNLOADS=never \
    UV_PYTHON_PREFERENCE=only-system

COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-dev --no-install-project

COPY ./ /app/
RUN uv sync --frozen --no-dev

FROM python:3.11 AS run
WORKDIR /app
RUN apt-get update && \
    apt-get upgrade -y && \
    apt-get clean && \
    groupadd --gid 2000 app && \
    useradd -rm -d /home/app -s /bin/bash -g app -u 2000 app

COPY --from=build-base-python --chown=app:app /app /app
RUN chown app:app /app

ENV PATH="/app/.venv/bin:$PATH"

USER app
EXPOSE 8501
CMD ["streamlit", "run", "main.py"]
