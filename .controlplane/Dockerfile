# syntax=docker/dockerfile:1
ARG RUBY_VERSION=3.4.13
FROM ruby:${RUBY_VERSION}-slim AS base

# Keep in sync with .node-version. ShakaPerf's native addon builds with
# node-gyp 13.2.0 during `pnpm install`; see `engines` in package.json.
ENV NODE_VERSION=22.22.3
ENV PNPM_VERSION=9.15.2

# Install system dependencies
RUN apt-get update && apt-get install -y \
      build-essential \
      curl \
      git \
      openssh-client \
      libpq-dev \
      postgresql-client \
    && rm -rf /var/lib/apt/lists/*

# Install Node.js, pinned to NODE_VERSION
RUN curl -fsSL "https://deb.nodesource.com/setup_${NODE_VERSION%%.*}.x" | bash - \
    && apt-get install -y "nodejs=${NODE_VERSION}-1nodesource1" \
    && rm -rf /var/lib/apt/lists/* \
    && node --version

# Install pnpm and yarn (yarn is needed to "prepare" git-hosted packages
# whose own scripts shell out to yarn — e.g. react-on-rails-rsc)
RUN npm install -g pnpm@$PNPM_VERSION yarn

# Install bundler
RUN gem install bundler

# ============================================================
# Build stage - install deps and compile assets
# ============================================================
FROM base AS build

WORKDIR /app

# Install Ruby gems (production only)
COPY Gemfile Gemfile.lock ./
RUN bundle config set without 'development test' && \
    bundle install --jobs=4 --retry=3

# Install Node packages.
# `pnpm install` also runs package.json's `postinstall` hook, which is
# `node scripts/apply-ppr-patches.js`. That script therefore has to be in the image
# *before* this layer runs, or the install aborts with MODULE_NOT_FOUND. Only the
# hook itself is copied, not all of `scripts/`, so that editing an unrelated script
# does not invalidate the install layer's cache.
# The hook is a no-op during the image build: it returns early unless ENABLE_PPR=true,
# which nothing here sets, so the `patches/` tree it would otherwise read is not
# needed until the `COPY . .` below.
COPY package.json pnpm-lock.yaml .npmrc ./
COPY scripts/apply-ppr-patches.js ./scripts/
RUN pnpm install --frozen-lockfile

# Copy app source
COPY . .

# Build production assets
ARG REACT_ON_RAILS_PRO_LICENSE
ARG SECRET_KEY_BASE=dummy_secret_for_asset_compilation
ARG RSC_CACHE_ENABLED=false
ARG REACT_COMPILER_ENABLED=false

RUN SECRET_KEY_BASE=$SECRET_KEY_BASE \
    REACT_ON_RAILS_PRO_LICENSE=$REACT_ON_RAILS_PRO_LICENSE \
    RSC_CACHE_ENABLED=$RSC_CACHE_ENABLED \
    REACT_COMPILER_ENABLED=$REACT_COMPILER_ENABLED \
    bin/build-production

# ============================================================
# Production stage - minimal runtime image
# ============================================================
FROM base AS production

WORKDIR /app

# Copy Ruby gems
COPY --from=build /usr/local/bundle /usr/local/bundle

# Copy node_modules
COPY --from=build /app/node_modules ./node_modules

# Copy app source
COPY . .

# Copy compiled assets and server bundle
COPY --from=build /app/public/packs ./public/packs
COPY --from=build /app/ssr-generated ./ssr-generated

# Copy entrypoint
COPY .controlplane/entrypoint.sh ./entrypoint.sh
RUN chmod +x entrypoint.sh

ENV RAILS_ENV=production \
    NODE_ENV=production \
    RAILS_SERVE_STATIC_FILES=true \
    RAILS_LOG_TO_STDOUT=true \
    PORT=3000

# Deployed git commit SHA. cpflow's `build-image --commit=<sha>` passes this as a
# build-arg (the image dockerignores `.git`, so there's no other runtime source);
# promoting it to ENV lets BuildMetadata surface it in the footer. Declared last
# so a new SHA only rebuilds these trivial metadata layers.
ARG GIT_COMMIT
ENV GIT_COMMIT=${GIT_COMMIT}

EXPOSE 3000

ENTRYPOINT ["/app/entrypoint.sh"]

CMD ["bash", "-c", "node node-renderer.js & RENDERER_PID=$! ; bundle exec rails server -b 0.0.0.0 -p $PORT & RAILS_PID=$! ; wait -n ; exit 1"]
