# syntax=docker/dockerfile:1.7
#
# Runner self-hosted conteinerizado do Relatorio JRC (staging).
# Espelha o runner canonico do jrc-staging-sq.
#
# Base: myoung34/github-runner pinada por digest (imutabilidade do base image).
# O AUTO-UPDATE em runtime NAO mantem este runner atual: como ele e efemero e o
# entrypoint limpa o state, cada start volta ao bin/ da imagem (cicd §8a, licao 87).
# Quem atualiza o binario e o bump deste FROM. O GitHub recusa o registro abaixo da
# versao minima ("runner version is out of date" + 404 em /actions/runner-registration):
# em 2026-12-18 a 2.319.1 caiu nisso e o runner entrou em crashloop.
# Releases: https://github.com/myoung34/docker-github-actions-runner/releases.
FROM myoung34/github-runner:2.339.1-ubuntu-jammy@sha256:93cc5d98cf2bda6d9bf5691f256a9290f8b5035fedf9ad0163c184c175eb1118

# docker-cli + compose plugin via socket-mount (sem docker-in-docker).
# Usa keyring .asc direto (evita `gpg --dearmor`, que falha em buildkit non-tty — cicd §4).
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        jq \
    && install -m 0755 -d /etc/apt/keyrings \
    && curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc \
    && chmod a+r /etc/apt/keyrings/docker.asc \
    && echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu jammy stable" \
        > /etc/apt/sources.list.d/docker.list \
    && apt-get update \
    && apt-get install -y --no-install-recommends \
        docker-ce-cli \
        docker-compose-plugin \
    && rm -rf /var/lib/apt/lists/*

COPY entrypoint.sh /usr/local/bin/jrc-entrypoint.sh
RUN chmod +x /usr/local/bin/jrc-entrypoint.sh

ENTRYPOINT ["/usr/local/bin/jrc-entrypoint.sh"]

# CRITICO: definir ENTRYPOINT zera o CMD herdado da imagem base.
# Sem isto, o runner configura -> exit 0 -> restart loop (cicd §1).
CMD ["./bin/Runner.Listener", "run", "--startuptype", "service"]
