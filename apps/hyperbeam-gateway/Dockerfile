FROM docker.io/oven/bun:1.5.0@sha256:01967713f1169462f5d7a800801b3371a1061262bb44b9425a9049cee5d8eed8 AS manifests
WORKDIR /repo
COPY . .
RUN mkdir /manifests \
  && find . -name package.json -not -path '*/node_modules/*' -exec cp --parents {} /manifests \; \
  && cp bun.lock /manifests

FROM docker.io/oven/bun:1.5.0@sha256:01967713f1169462f5d7a800801b3371a1061262bb44b9425a9049cee5d8eed8
WORKDIR /app
ENV NODE_ENV=production

COPY --from=manifests /manifests ./
RUN bun install --frozen-lockfile --production --filter hyperbeam-gateway

COPY tsconfig.json ./
COPY packages ./packages
COPY apps/hyperbeam-gateway ./apps/hyperbeam-gateway
RUN mkdir -p /app/data && chown bun:bun /app/data

USER bun
EXPOSE 3000
CMD ["bun", "apps/hyperbeam-gateway/src/main.ts"]
