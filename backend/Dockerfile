FROM node:20-alpine AS builder

ENV NODE_ENV=development

# Install build tools for native modules
RUN apk add --no-cache python3 make g++

WORKDIR /usr/src/app

# Install all dependencies for building
COPY package*.json ./
RUN npm ci

# Copy source and build
COPY . ./
RUN npm run build

FROM node:20-alpine AS runner

ENV NODE_ENV=production
WORKDIR /usr/src/app

# Install only production dependencies
COPY package*.json ./
RUN npm ci --omit=dev --production

# Copy built artifacts
COPY --from=builder /usr/src/app/dist ./dist

EXPOSE 3000

CMD ["node", "dist/main.js"]
