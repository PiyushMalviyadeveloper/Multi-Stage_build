FROM node:18 AS builder

WORKDIR /app

COPY . .

RUN npm install 

EXPOSE 3000

CMD ["node","app.js"] 


