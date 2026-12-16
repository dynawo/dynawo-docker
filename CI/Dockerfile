# Copyright (c) 2015-2026, RTE (http://www.rte-france.com)
# See AUTHORS.txt
# All rights reserved.
# This Source Code Form is subject to the terms of the Mozilla Public
# License, v. 2.0. If a copy of the MPL was not distributed with this
# file, you can obtain one at http://mozilla.org/MPL/2.0/.
# SPDX-License-Identifier: MPL-2.0
#
# This file is part of Dynawo, an hybrid C++/Modelica open source time domain simulation tool for power systems.
FROM oraclelinux:8 as builder
LABEL maintainer Florentine Rosiere "florentine.rosiere@rte-france.com"

RUN dnf install -y oracle-epel-release-el8 \
&& dnf config-manager --set-enabled ol8_codeready_builder \
&& dnf upgrade -y \
&& dnf install -y \
  git \
  gcc \
  gcc-c++ \
  gcc-gfortran \
  autoconf \
  automake \
  make \
  libtool \
  cmake \
  hwloc \
  java-1.8.0-openjdk-devel \
  blas-devel \
  lapack-devel \
  expat-devel \
  glibc-devel \
  sqlite-devel \
  libarchive-devel \
  zlib-devel \
  libcurl-devel \
  curl \
  flex \
  bison \
  chrpath \
  gettext \
  patch \
  wget \
  python3-devel \
  python3-pip \
  python3-lxml \
  ncurses-devel \
  readline-devel \
  unzip \
  perl-Digest-MD5 \
  boost-devel \
  gtest-devel \
  gmock-devel \
  xz \
  tar \
  rsync \
  cppzmq-devel \
&& dnf clean all \
&& rm -rf /var/cache/dnf/* \
&& pip3 install psutil

# Dynawo branch used to build OpenModelica and the 3rd parties (docker build --build-arg DYNAWO_BRANCH=<branch>)
ARG DYNAWO_BRANCH=master

RUN git clone -b ${DYNAWO_BRANCH} https://github.com/dynawo/dynawo.git dynawo \
&& cd dynawo \
&& echo $'#!/bin/bash \n\
export DYNAWO_HOME=$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)\n\
\n\
export DYNAWO_SRC_OPENMODELICA=/opt/OpenModelica/Source\n\
export DYNAWO_INSTALL_OPENMODELICA=/opt/OpenModelica/Install\n\
\n\
export DYNAWO_LOCALE=en_GB\n\
export DYNAWO_RESULTS_SHOW=false\n\
export DYNAWO_BROWSER=xdg-open\n\
export DYNAWO_PYTHON_COMMAND=python3\n\
\n\
export DYNAWO_NB_PROCESSORS_USED=2\n\
\n\
export DYNAWO_BUILD_TYPE=Debug\n\
\n\
export DYNAWO_THIRD_PARTY_INSTALL_DIR=/opt/dynawo/3rParty\
\n\
$DYNAWO_HOME/util/envDynawo.sh $@' > myEnvDynawo.sh \
&& chmod +x myEnvDynawo.sh \
&& ./myEnvDynawo.sh build-omcDynawo \
&& rm -rf /opt/OpenModelica/Source \
&& rm -rf /opt/OpenModelica/Install/share \
&& ./myEnvDynawo.sh build-3rd-party \
&& sed -i 's/Debug/Release/' myEnvDynawo.sh \
&& sed -i 's/3rParty/3rPartyRelease/' myEnvDynawo.sh \
&& ./myEnvDynawo.sh build-3rd-party \
&& cd .. \
&& rm -rf dynawo

CMD ["/bin/bash"]

FROM oraclelinux:8
LABEL maintainer Florentine Rosiere "florentine.rosiere@rte-france.com"

RUN dnf install -y oracle-epel-release-el8 \
&& dnf config-manager --set-enabled ol8_codeready_builder \
&& dnf upgrade -y \
&& dnf install -y \
  blas-devel \
  lapack-devel \
  git \
  cmake \
  gcc \
  gcc-c++ \
  gcc-gfortran \
  make \
  hwloc \
  expat \
  sqlite \
  libcurl \
  readline \
  ncurses \
  libarchive-devel \
  gtest-devel \
  gmock-devel \
  patch \
  wget \
  curl \
  boost-devel \
  python3 \
  python3-devel \
  python3-pip \
  python3-lxml \
  binutils \
  autoconf \
  automake \
  zlib-devel \
  lcov \
  rubygems \
  unzip \
  xz \
  tar \
  bash-completion \
  libtool \
  vim \
  gdb \
  mpich-devel \
  environment-modules \
  gperftools-devel \
  doxygen \
  rsync \
&& dnf clean all \
&& rm -rf /var/cache/dnf/* \
&& pip3 install psutil coverage gcovr

COPY --from=builder /opt/OpenModelica /opt/OpenModelica
COPY --from=builder /opt/dynawo/3rParty /opt/dynawo/3rParty
COPY --from=builder /opt/dynawo/3rPartyRelease /opt/dynawo/3rPartyRelease
