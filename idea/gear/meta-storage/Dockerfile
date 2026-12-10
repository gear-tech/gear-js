FROM node:24-alpine@sha256:0b019592717d952c939500c73f855a8441f7b6d0b9ad4b4cdcaf086c7de477c4 AS builder

WORKDIR /src

COPY . .

RUN yarn workspaces focus @gear-js/api gear-idea-common gear-idea-meta-storage gear-js
RUN yarn build:gear-idea-meta-storage

FROM node:24-alpine@sha256:0b019592717d952c939500c73f855a8441f7b6d0b9ad4b4cdcaf086c7de477c4 AS deps

WORKDIR /deps

COPY package.json .
COPY yarn.lock .
COPY .yarn .yarn
COPY .yarnrc.yml .
COPY apis/gear/package.json apis/gear/package.json
COPY idea/gear/common/package.json idea/gear/common/package.json
COPY idea/gear/meta-storage/package.json idea/gear/meta-storage/package.json

RUN yarn workspaces focus @gear-js/api gear-idea-common gear-idea-meta-storage gear-js --production

FROM gcr.io/distroless/nodejs24-debian13:nonroot@sha256:5fdb66b60fd1637afb585b529db7d4a3c58df77d6deecae93e6fb918844497fe

COPY --from=deps /deps/node_modules /src/node_modules
COPY --from=deps /deps/apis/gear /src/apis/gear
COPY --from=deps /deps/idea/gear/common /src/idea/gear/common
COPY --from=deps /deps/idea/gear/meta-storage /src/idea/gear/meta-storage
COPY --from=builder /src/apis/gear/lib /src/apis/gear/lib
COPY --from=builder /src/idea/gear/common/dist /src/idea/gear/common/dist
COPY --from=builder /src/idea/gear/meta-storage/dist /src/idea/gear/meta-storage/dist
COPY --from=builder /src/idea/gear/meta-storage/swagger.yaml /src/idea/gear/meta-storage/swagger.yaml

WORKDIR /src/idea/gear/meta-storage
CMD ["dist/server.js"]
