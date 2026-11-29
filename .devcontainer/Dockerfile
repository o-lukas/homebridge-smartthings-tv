FROM mcr.microsoft.com/devcontainers/javascript-node:26-trixie

# Install homebridge
RUN curl -sSfL https://repo.homebridge.io/KEY.gpg | gpg --dearmor -o /usr/share/keyrings/homebridge.gpg \
    && echo "deb [signed-by=/usr/share/keyrings/homebridge.gpg] https://repo.homebridge.io stable main" > /etc/apt/sources.list.d/homebridge.list \
    && apt-get update \
    && apt-get install -y --no-install-recommends \
        homebridge \
        iputils-ping \
        python3 \
        pipx \
    && rm -rf /var/lib/apt/lists/*

# Install pre-commit and commitizen globally (Debian blocks system-wide pip installs, PEP 668)
RUN pipx install --global pre-commit \
    && pipx install --global commitizen
