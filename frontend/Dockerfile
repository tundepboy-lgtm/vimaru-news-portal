# --- Giai đoạn 1: build bằng Vite ---
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
# URL này được "nướng" vào code lúc build; trình duyệt của người dùng sẽ gọi trực tiếp
ARG VITE_API_BASE_URL=http://localhost:4000/api
ARG VITE_AUTH_BASE_URL=http://localhost:5000/api
ENV VITE_API_BASE_URL=$VITE_API_BASE_URL
ENV VITE_AUTH_BASE_URL=$VITE_AUTH_BASE_URL
RUN npm run build

# --- Giai đoạn 2: phục vụ file tĩnh bằng Nginx ---
FROM nginx:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
