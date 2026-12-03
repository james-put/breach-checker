#FROM nginx:alpine
FROM node:24-alpine AS lint
LABEL maintainer="student.student@student.com"
# --- Etap 1: kontrola jakości HTML (narzędzia potrzebne tylko podczas budowania) ---
RUN npm install -g htmlhint@1.9.2
WORKDIR /site
COPY index.html style.css script.js ./
RUN htmlhint index.html

# --- Etap 2: obraz końcowy - sam nginx i pliki strony ---
FROM nginx:alpine
LABEL maintainer="student.student@student.com"
COPY --from=lint /site/ /usr/share/nginx/html/
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
