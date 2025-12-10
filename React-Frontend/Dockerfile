# Stage 1: Build React
FROM node:18 AS build
WORKDIR /app

# انسخ ملفات package.json و package-lock.json بس
COPY package*.json ./

# ثبت الـ dependencies
RUN npm install

# انسخ باقي الملفات
COPY . .

# اعمل build للـ React
RUN npm run build

# Stage 2: Nginx Runtime
FROM nginx:alpine
WORKDIR /usr/share/nginx/html

# انسخ الـ build الناتج من المرحلة الأولى
# COPY --from=build /app/build .
COPY --from=build /app/dist /usr/share/nginx/html

# انسخ config الـ nginx
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
