FROM nginxinc/nginx-unprivileged:stable-alpine

RUN rm -f /etc/nginx/conf.d/default.conf
LABEL org.opencontainers.image.source="https://github.com/Dhyperfox/devops-lab"
COPY nginx/nginx.conf /etc/nginx/nginx.conf
COPY nginx/upstreams/ /etc/nginx/upstreams/
COPY nginx/conf.d/ /etc/nginx/conf.d/

COPY index.html /usr/share/nginx/html/
COPY css/ /usr/share/nginx/html/css/
COPY js/ /usr/share/nginx/html/js/
