ARG BUILD_ARCH=aarch64

# Selecteer de juiste image op basis van de architectuur linux/arm64=aarch64_image linux/amd64=amd64_image
FROM ghcr.io/bitfocus/companion/companion:5.2.0-10345-main-dbb87de596@sha256:810a33fe7f88f2617e50108d168561703da42ba3102ddc48e85cff732231a162 AS aarch64_image
FROM ghcr.io/bitfocus/companion/companion:5.2.0-10345-main-dbb87de596@sha256:091bb1c0727cc8744a216e24ccd15dea921d41226f71b6069c5cf0faccd306b5 AS amd64_image

# De eigenlijke image die wordt gebruikt
FROM ${BUILD_ARCH}_image

USER root

# Kopieer het startup script
COPY run.sh /run_companion.sh
RUN chmod +x /run_companion.sh

# Verander het entrypoint
ENTRYPOINT ["/run_companion.sh"]
