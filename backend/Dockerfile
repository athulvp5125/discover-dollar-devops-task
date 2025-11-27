# backend/Dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN if [ -f package-lock.json ]; then npm ci --only=production; else npm install --only=production; fi
COPY --chown=node:node . .
ENV NODE_ENV=production
ARG PORT=3000
ENV PORT=${PORT}
EXPOSE ${PORT}
USER node
CMD ["npm", "start"]
