FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
COPY public ./public
RUN npm run build
CMD ["node", "build/orchestrator.js"]
