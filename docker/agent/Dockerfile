FROM ghcr.io/openwallet-foundation/acapy-agent:1.8.0 AS base

# Install webvh plugin from acapy-plugins repository
USER root

RUN pip install git+https://github.com/digital-credential-frameworks/acapy-plugins@1.8.0#subdirectory=webvh

# Switch back to default aries user
USER aries

ENTRYPOINT ["/bin/bash", "-c", "aca-py \"$@\"", "--"]
CMD ["start"]
