FROM node:lts-alpine@sha256:5f34ae846dc28d3666d2929d94301a3cf79ca946c36f467525ee869dfb171e33
RUN apk add --no-cache openssl && test -x /usr/bin/openssl
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev --ignore-scripts
ARG PORTCULLIO_VERSION=unknown
ENV PORTCULLIO_VERSION=$PORTCULLIO_VERSION
COPY index.js auth.js state.js views.js agentClient.js generate-recovery-code.js loginThrottle.js csrf.js vaultId.js tls.js ./
COPY public ./public
EXPOSE 8080
CMD ["node", "index.js"]
