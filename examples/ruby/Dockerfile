# Stage 1: Build the application
FROM ruby:3.1-slim-buster AS builder

# Set the working directory
WORKDIR /usr/src/app

# Copy the Gemfile and install dependencies
COPY Gemfile Gemfile.lock ./
RUN bundle install

# Copy the source code
COPY . .

# Stage 2: Create the final image
FROM ruby:3.1-slim-buster

# Set the working directory
WORKDIR /root/

# Copy the installed gems and the application code from the builder stage
COPY --from=builder /usr/local/bundle /usr/local/bundle
COPY --from=builder /usr/src/app /usr/src/app

# Set the entrypoint
WORKDIR /usr/src/app
CMD ["ruby", "main.rb"]
