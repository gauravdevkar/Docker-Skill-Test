FROM node:20-alpine

# Set working directory
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm install 

# Copy application source code
COPY . .

# Expose application port
EXPOSE 3003

# Start the application
CMD ["node", "app.js"]