FROM node:18-slim

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

EXPOSE 5173

# Vite necesita --host para que Docker pueda mapear el puerto
CMD ["npm", "run", "dev", "--", "--host"]