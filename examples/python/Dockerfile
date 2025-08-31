# Stage 1: Build the application
FROM python:3.9-slim-buster AS builder

# Set the working directory
WORKDIR /app

# Copy the requirements file and install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy the source code
COPY . .

# Stage 2: Create the final image
FROM alpine:latest

# Install necessary packages
RUN apk --no-cache add python3

# Set the working directory
WORKDIR /root/

# Copy the installed packages and the application code from the builder stage
COPY --from=builder /usr/local/lib/python3.9/site-packages /usr/local/lib/python3.9/site-packages
COPY --from=builder /app /app

# Set the entrypoint
WORKDIR /app
CMD ["python3", "main.py"]
