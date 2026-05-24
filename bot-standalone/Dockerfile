FROM node:20-slim
WORKDIR /app
COPY package.json .
RUN npm install
COPY bot.mjs .
CMD ["node", "bot.mjs"]
