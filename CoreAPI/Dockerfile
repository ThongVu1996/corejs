# FROM mcr.microsoft.com/dotnet/sdk:9.0
#
# # Install debugging tools
# RUN apt-get update \
#     && apt-get install -y --no-install-recommends \
#     unzip \
#     procps \
#     curl \
#     && curl -sSL https://aka.ms/getvsdbgsh | bash /dev/stdin -v latest -l /remote_debugger \
#     && apt-get clean \
#     && rm -rf /var/lib/apt/lists/*
#
# WORKDIR /app
#
# # Copy project file and restore dependencies
# COPY *.csproj ./
# RUN dotnet restore
#
# # Copy source code
# COPY . ./
#
# # Environment variables
# ENV ASPNETCORE_ENVIRONMENT=Development
# ENV ASPNETCORE_URLS=http://+:80
# ENV DOTNET_USE_POLLING_FILE_WATCHER=1
#
# # Expose ports
# EXPOSE 80
# EXPOSE 2222
#
# # Entrypoint for debugging or running
# ENTRYPOINT ["dotnet", "watch", "run", "--urls=http://+:80"]

# --- Giai đoạn 1: Build (Dùng SDK nặng để biên dịch code) ---
FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
WORKDIR /src

# Chỉ copy file csproj trước để tận dụng Docker Cache (giúp build nhanh hơn)
COPY *.csproj ./
RUN dotnet restore

# Copy toàn bộ source code và thực hiện Publish (Biên dịch ra file chạy)
COPY . ./
# -c Release: Tối ưu hiệu năng
# -o /app: Xuất file ra thư mục /app
RUN dotnet publish -c Release -o /app/publish

# --- Giai đoạn 2: Runtime (Dùng bản Runtime siêu nhẹ để chạy) ---
FROM mcr.microsoft.com/dotnet/aspnet:9.0 AS final
WORKDIR /app
EXPOSE 80

# Copy file đã biên dịch từ giai đoạn 'build' sang giai đoạn này
COPY --from=build /app/publish .

# Thiết lập biến môi trường cho Production
ENV ASPNETCORE_URLS=http://+:80
# Tắt chế độ Development (trừ khi bạn thực sự cần nó trên K8s)
ENV ASPNETCORE_ENVIRONMENT=Production 

# Chạy file DLL (Thay 'TenProjectCuaBan.dll' bằng tên thật file dll của bạn)
# Bạn có thể xem tên file trong file .csproj
ENTRYPOINT ["dotnet", "CoreAPI.dll"]
