FROM node:24-alpine

RUN npm install --global npm@12.2.2

WORKDIR /app
COPY package*.json ./
RUN npm install --omit=dev
COPY server.js .

USER node
EXPOSE 3000
CMD ["node", "server.js"]

