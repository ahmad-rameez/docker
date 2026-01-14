FROM node:14

WORKDIR /app

COPY package.json ./

RUN npm install

COPY *.mjs ./

EXPOSE 3000

CMD ["node", "app.mjs"]