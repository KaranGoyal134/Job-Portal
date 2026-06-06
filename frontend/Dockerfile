FROM node:18 AS build

WORKDIR /app

COPY package*.json ./
RUN npm install

FROM node:18-alpine

WORKDIR /app

COPY --from=build /app/node_modules ./node_modules

COPY . .

EXPOSE 5173

CMD ["npm", "run", "dev", "--", "--host"]