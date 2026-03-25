FROM node:18 AS builder

WORKDIR /app

COPY  package*.json .

RUN npm install 

COPY . .

#stage 2 
FROM node:18-alpine

WORKDIR /app

COPY --from=builder /app /app

EXPOSE 3000

CMD ["node","app.js"] 


