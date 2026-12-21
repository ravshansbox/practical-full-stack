FROM node:20-alpine AS base
WORKDIR /app
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml schema.prisma tsconfig.json ./
RUN corepack enable

FROM base AS dev
RUN pnpm install
COPY . ./
RUN pnpm run build

FROM base AS prod
RUN pnpm install --prod --ignore-scripts

FROM base
COPY --from=dev /app/dist ./
COPY --from=prod /app/node_modules ./node_modules
CMD pnpm run prisma:db:push && node ./src/index.js
