ARG BUILD_FROM
FROM $BUILD_FROM
RUN apk add --no-cache nginx
COPY nginx.conf /etc/nginx/nginx.conf
COPY www /var/www/opsdeck
CMD ["nginx", "-g", "daemon off;"]
