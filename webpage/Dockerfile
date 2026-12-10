# Production dependencies only, resolved straight from the lockfile so the
# runtime image never carries the toolchain.
FROM node:26.14.0-alpine@sha256:454d0b047f8c94058fee4e5c4c05c6ff84eb61989321c334cbb6f343f295a9eb AS deps

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci --omit=dev


FROM node:26.14.0-alpine@sha256:454d0b047f8c94058fee4e5c4c05c6ff84eb61989321c334cbb6f343f295a9eb AS builder

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci

# Copy only the build inputs, so the host's node_modules never reaches the image.
COPY tsconfig.json ./
# The composer's client bundle: vite.config.mts drives the build and bakes
# platform/ into a static JSON, and client/composer/tsconfig.json is what tells
# Vite to use the automatic JSX runtime. All three are build inputs.
COPY vite.config.mts ./
COPY client ./client
COPY platform ./platform
COPY src ./src
COPY tools ./tools
COPY views ./views
COPY assets ./assets

RUN npm run build


FROM node:26.14.0-alpine@sha256:454d0b047f8c94058fee4e5c4c05c6ff84eb61989321c334cbb6f343f295a9eb AS final

WORKDIR /app

ENV NODE_ENV=production

COPY --from=deps /app/node_modules ./node_modules
COPY --from=builder /app/dist ./dist

USER node

EXPOSE 8080

CMD ["node", "/app/dist/app.js"]
