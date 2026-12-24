FROM node:26 AS build

# Create a directory for the build and populate it with repo
COPY ./ /opt/curl-build/

WORKDIR /opt

# Install the prerequisites for the project
RUN echo "## Update and install packages" && \
    apt-get -qq -y update && \
    apt-get -qq install -y --no-install-recommends \
        binutils \
        build-essential \
        ca-certificates \
        file \
        git \
        python3 \
        python3-pip && \
    echo "## Done"

# Build curlconverter.github.io distribution
WORKDIR /opt/curl-build
RUN npm install && npm run build


# Create a new image from the build containing just the web content
FROM nginx:latest
COPY --from=build /opt/curl-build/dist /usr/share/nginx/html


LABEL maintainer="contact@lemonlemmings.co.uk" \
      org.label-schema.name="curlconverter.github.io" \
      org.label-schema.description="A container containing the curlconverter.github.io demonstration web app" \
      org.label-schema.url="https://curlconverter.com" \
      org.label-schema.vcs-url="https://github.com/curlconverter/curlconverter.github.io" \
      org.label-schema.docker.dockerfile="/docker/Dockerfile"
