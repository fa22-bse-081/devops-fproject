FROM node:20-bullseye-slim AS builder
WORKDIR /app

# Install dependencies
COPY package*.json ./
RUN npm ci --silent || npm install --silent

# If building native add-ons is needed, install build deps (optional)
RUN apt-get update && apt-get install -y --no-install-recommends python3 build-essential ca-certificates && rm -rf /var/lib/apt/lists/*

# Prevent Node OOM on large builds
ENV NODE_OPTIONS=--max_old_space_size=4096

# Copy and build
COPY . .
RUN npm run build || (echo "Build failed, printing verbose logs..." && npm run build --if-present --loglevel verbose)

FROM nginx:stable-alpine AS runner
COPY --from=builder /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
