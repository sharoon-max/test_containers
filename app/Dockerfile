FROM node:alpine
WORKDIR /Documents
COPY ./package*.json .
RUN npm install
COPY ./index.js .
CMD ["node","index.js"]
