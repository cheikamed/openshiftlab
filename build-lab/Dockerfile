FROM nginx:latest

RUN echo '<h1>Hello OpenShift - Build Dockerfile local</h1>' > /usr/share/nginx/html/index.html

EXPOSE 8080

CMD ["nginx", "-g", "daemon off;"]