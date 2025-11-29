# === Giai đoạn 1: Build ===
FROM node:18-alpine AS builder

WORKDIR /app

# Cài đặt pnpm toàn cục bằng npm
RUN npm install -g pnpm

# Copy file quản lý package trước
COPY pnpm-lock.yaml ./ 
COPY package.json ./

# --- THÊM KIỂM TRA 1 ---
# In ra nội dung package.json để xem script build có đúng không
RUN echo "--- Checking package.json content ---" && cat package.json && echo "--- End package.json ---"
# --- KẾT THÚC KIỂM TRA 1 ---

# Cài đặt các thư viện
RUN pnpm install --frozen-lockfile 

# --- THÊM KIỂM TRA 2 ---
# Kiểm tra xem vite có được cài vào node_modules/.bin không
RUN echo "--- Checking for vite executable ---" && ls -l node_modules/.bin/vite || echo "!!! Vite executable NOT FOUND in node_modules/.bin !!!" && echo "--- End vite check ---"
# --- KẾT THÚC KIỂM TRA 2 ---

# Copy toàn bộ source code còn lại
COPY . .

# Chạy lệnh build 
# --- THỬ GỌI TRỰC TIẾP (NẾU KIỂM TRA 2 THẤY VITE) ---
# Thử gọi thẳng vite thay vì qua pnpm run
RUN echo "Attempting to run build command..."
# RUN pnpm run build # Comment lệnh cũ lại
RUN ./node_modules/.bin/vite build # Thử gọi trực tiếp
# --- KẾT THÚC THỬ GỌI TRỰC TIẾP ---

# === Giai đoạn 2: Serve ===
# ... (Phần Nginx giữ nguyên) ...
FROM nginx:1.25-alpine 
WORKDIR /usr/share/nginx/html
RUN rm -rf ./*
COPY --from=builder /app/dist . 
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]