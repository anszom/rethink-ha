# Builds rethink from a fork branch. The Supervisor runs this on the Home Assistant host.
FROM alpine:3.24 AS build
WORKDIR /app
RUN apk add --no-cache git nodejs npm
ARG RETHINK_REPO=https://github.com/theNorr/rethink.git
ARG RETHINK_BRANCH=f-v7-f-washer-dryer
# Changes whenever the branch moves, so a rebuild clones the new commit instead of reusing the cached layer
ADD https://api.github.com/repos/theNorr/rethink/git/refs/heads/f-v7-f-washer-dryer /tmp/branch-ref.json
RUN git clone --depth 1 --branch "$RETHINK_BRANCH" "$RETHINK_REPO" . \
    && npm ci --ignore-scripts \
    && GIT_REVISION="$(git rev-parse --short HEAD)" npm run build \
    && npm prune --omit=dev

FROM alpine:3.24
WORKDIR /app
RUN apk upgrade --no-cache && apk add --no-cache nodejs ca-certificates
COPY --from=build /app/package.json /app/package-lock.json ./
COPY --from=build /app/node_modules ./node_modules
COPY --from=build /app/dist ./dist
CMD ["node", "dist/rethink-cloud.js"]
