FROM node:22.12-alpine

WORKDIR /compliments
COPY pnpm-workspace.yaml package.json pnpm-lock.yaml ./
COPY apps/backend/package.json apps/backend/package.json

RUN npm i -g pnpm && pnpm install --frozen-lockfile --filter ./apps/backend...

# 빌드 캐시를 위해 디펜던시 설치 후에 소스를 복사함
COPY . .

WORKDIR /compliments/apps/backend
EXPOSE 3000
CMD ["pnpm","start:dev"]  