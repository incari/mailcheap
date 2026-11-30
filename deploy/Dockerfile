# Production image for the self-hosted MailCheap at mailcheap.racana.dev.
# Built by .github/workflows/sync-build.yml and published to ghcr.io/incari/mailcheap.
# No secrets go in here: they come from the .env file on the server at runtime.
FROM node:22-bookworm-slim AS build
WORKDIR /app
ENV NEXT_TELEMETRY_DISABLED=1
COPY package.json package-lock.json ./
RUN npm ci --no-audit --no-fund

# Upstream pinned a Next.js with a known vulnerability (16.4.1). Raise it to MIN_NEXT only while
# upstream is older, so this fork never has to edit package.json and syncs stay conflict-free.
ARG MIN_NEXT=16.4.6
RUN node -e "const c=(a,b)=>{a=a.split('.').map(Number);b=b.split('.').map(Number);for(let i=0;i<3;i++){if(a[i]!==b[i])return a[i]-b[i]}return 0};process.exit(c(require('next/package.json').version,process.env.MIN_NEXT)<0?1:0)" \
	|| npm install --no-save --no-audit --no-fund next@$MIN_NEXT eslint-config-next@$MIN_NEXT

COPY . .
# Public pages read APP_URL at build time. Not a secret.
ARG APP_URL
ENV APP_URL=$APP_URL
RUN npm run build

FROM node:22-bookworm-slim
WORKDIR /app
ENV NODE_ENV=production NEXT_TELEMETRY_DISABLED=1
COPY --from=build --chown=node:node /app ./
USER node
EXPOSE 3000
CMD ["npx", "next", "start", "-H", "0.0.0.0", "-p", "3000"]
