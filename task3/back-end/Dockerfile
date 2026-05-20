# Use the official Ubuntu latest version image as the base image
FROM ubuntu:latest

# Update and upgrade the system packages
RUN apt-get update && apt-get upgrade -y

# Remove if necessary, the EXTERNALLY-MANAGED file to manage Python packages
RUN rm /usr/lib/python*/EXTERNALLY-MANAGED || true

# Install Python 3 and pip3
RUN apt-get install -y python3 python3-pip

# Install Flask using pip3
RUN pip3 install --break-system-packages flask

# Install Flask-CORS using pip3
RUN pip3 install --break-system-packages flask-cors

# Set the working directory in the container to /app
WORKDIR /app

# Copy the api.py file from the current directory to the /app directory in the container
COPY ./api.py /app/api.py

# Execute a command when the container starts
CMD [ "python3", "api.py" ]