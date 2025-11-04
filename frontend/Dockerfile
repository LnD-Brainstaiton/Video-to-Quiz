FROM node:20 as build

# Set the working directory for the build
WORKDIR /app

# Copy package.json and package-lock.json to leverage Docker cache
COPY package*.json ./

# Install project dependencies
RUN npm install

# Copy the rest of your app's source code
COPY . .

# Build the application for production, which creates the 'dist' folder
RUN npm run build -- --configuration production

# Use a small and efficient Nginx image
FROM nginx:alpine

COPY --from=build /app/dist/quizapp/browser /usr/share/nginx/html

# Copy the custom Nginx configuration file
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Expose port 80 to the outside world
EXPOSE 80