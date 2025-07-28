FROM texlive/texlive:latest

RUN apt-get update \
  && apt-get install -y --no-install-recommends \
  ca-certificates \
  curl \
  wget \
  git \
  build-essential \
  biber \
  chktex \
  && apt-get clean -y