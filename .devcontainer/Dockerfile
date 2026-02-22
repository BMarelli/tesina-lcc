FROM texlive/texlive:latest

RUN apt-get update \
  && apt-get install -y --no-install-recommends \
  ca-certificates \
  curl \
  wget \
  git \
  build-essential \
  texlive-xetex \
	zathura \
	latexmk \
	texlive-luatex \
	texlive-science \
	texlive-extra-utils \
	texlive-bibtex-extra \
  python3-pygments \
  biber \
	texlive-fonts-extra \
	chktex \
  texlive-lang-spanish \
  && apt-get clean -y