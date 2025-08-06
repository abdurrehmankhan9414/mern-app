# Use official Node.js image
FROM node:18

# Set working directory
WORKDIR /app

# Copy package files and install dependencies
COPY package*.json ./
RUN npm install

# Copy rest of the app
COPY . .

# Expose port (same as in .env)
EXPOSE 5000

# Start the app
CMD ["npm", "run", "dev"]
