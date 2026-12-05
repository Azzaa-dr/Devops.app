FROM node:24-slim AS build
WORKDIR /app
COPY package*.json ./
RUN npm config set fetch-retries 5 \
 && npm config set fetch-retry-mintimeout 20000 \
 && npm config set fetch-retry-maxtimeout 120000 \
 && npm config set fetch-timeout 300000 \
 && npm ci --no-audit --no-fund
COPY . .
RUN npm run build
RUN mkdir /out && (cp -r dist/*/browser/. /out/ 2>/dev/null || cp -r dist/*/. /out/)

FROM nginx:alpine
COPY --from=build /out /usr/share/nginx/html
EXPOSE 80
