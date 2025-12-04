# Use small nginx image
FROM nginx:alpine

# Remove default nginx content (optional)
RUN rm -rf /usr/share/nginx/html/*

# Copy site files into nginx html dir
COPY . /usr/share/nginx/html

# Expose port 80
EXPOSE 80

# Use nginx default command (runs in foreground)
CMD ["nginx", "-g", "daemon off;"]
