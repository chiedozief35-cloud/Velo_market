FROM node:24-alpine

WORKDIR /app

COPY package.json .
COPY server.js .

EXPOSE 3002

USER node

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s \
  CMD ["node", "-e", "fetch('http://127.0.0.1:' + (process.env.PORT || 3002) + '/health').then(response => process.exit(response.ok ? 0 : 1), () => process.exit(1))"]

CMD ["node", "server.js"]
