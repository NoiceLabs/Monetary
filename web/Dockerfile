# syntax=docker/dockerfile:1
# Stage 1: Serve the pre-built Vite application with nginx.
#
# Build the frontend on the host first:
#   cd web && npm run build    (or yarn build)
# Then: podman-compose up --build
#
# This avoids npm's "Exit handler never called!" bug in rootless
# container builds. The build output lives in web/dist/.
FROM nginx:alpine AS runtime

# Remove default nginx static content.
RUN rm -rf /usr/share/nginx/html/*

# Copy the pre-built Vite output (built on the host with `npm run build`).
COPY dist /usr/share/nginx/html

# Copy our main nginx.conf (includes writable pid path for rootless containers).
COPY nginx.conf /etc/nginx/nginx.conf

# Create writable cache/pid directories for the non-root nginx user
# (rootless Podman cannot bind to privileged ports or write to root-owned dirs).
RUN mkdir -p /var/cache/nginx/client_temp /var/cache/nginx/proxy_temp \
        /var/cache/nginx/fastcgi_temp /var/cache/nginx/uwsgi_temp \
        /var/cache/nginx/scgi_temp /var/run/nginx \
    && chown -R nginx:nginx /var/cache/nginx /var/run/nginx /usr/share/nginx/html

# nginx runs as a non-root user by default.
USER nginx

EXPOSE 5173

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD wget --no-verbose --tries=1 --spider http://localhost:5173/ || exit 1

CMD ["nginx", "-g", "daemon off;"]
