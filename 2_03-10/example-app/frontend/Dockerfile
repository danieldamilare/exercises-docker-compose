FROM node:14-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .

ENV PORT=5001

CMD ["npm", "start"]
