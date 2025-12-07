# Build Stage
FROM alpine:3.18 as builder

WORKDIR /app

RUN echo "Hello World" > index.html

# Stage 2
FROM nginx:1.15.12-alpine

COPY --from=builder /app/index.html /usr/share/nginx/html/

EXPOSE 80

ENTRYPOINT ["nginx", "-g", "daemon off;"]
